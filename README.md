<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>SCI‑FI ARMORY — CYBER UI</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
:root{
  --bg:#000;
  --panel:#0b0b0b;
  --red:#ff2a2a; 
  --redSoft:#ff5a5a;
  --border:#7f1d1d;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,Helvetica,sans-serif;
  background:var(--bg);
  color:var(--red);
  overflow-x:hidden;
}

/* SCANLINE */
body::before{
  content:"";
  position:fixed;
  inset:0;
  pointer-events:none;
  background:repeating-linear-gradient(
    to bottom,
    rgba(255,0,0,0.04),
    rgba(255,0,0,0.04) 1px,
    transparent 2px,
    transparent 4px
  );
  animation:scan 6s linear infinite;
}
@keyframes scan{
  from{background-position:0 0}
  to{background-position:0 100%}
}

/* HEADER */
header{
  padding:16px 20px;
  background:#050505;
  border-bottom:1px solid var(--border);
  display:flex;
  justify-content:space-between;
  align-items:center;
  font-weight:bold;
  text-shadow:0 0 10px var(--red);
}

/* NOTICE */
.notice{
  margin:16px;
  padding:14px;
  border:1px solid var(--border);
  border-radius:10px;
  font-size:14px;
}

/* CONTROLS */
.controls{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  padding:0 16px 16px;
}
select,input,button{
  background:#050505;
  color:var(--red);
  border:1px solid var(--border);
  padding:8px 10px;
  border-radius:8px;
}
input::placeholder{color:#ff7777}
button{cursor:pointer}

/* GRID */
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:16px;
  padding:16px;
}
.card{
  background:var(--panel);
  border:1px solid var(--border);
  border-radius:14px;
  padding:14px;
  transition:.25s;
  position:relative;
}
.card:hover{
  box-shadow:0 0 20px var(--red);
  transform:translateY(-4px);
}
.card h3{
  margin:6px 0;
  color:var(--redSoft);
  text-shadow:0 0 6px var(--red);
}
.tag{
  display:inline-block;
  font-size:11px;
  padding:4px 8px;
  border:1px solid var(--border);
  border-radius:6px;
  margin-right:4px;
  margin-bottom:6px;
}

/* ADMIN */
.admin{
  position:fixed;
  right:0;top:0;
  width:320px;
  height:100%;
  background:#020202;
  border-left:1px solid var(--border);
  padding:16px;
  transform:translateX(100%);
  transition:.3s;
}
.admin.open{transform:translateX(0)}
.admin h3{margin-top:0}
.admin-item{font-size:13px;margin-bottom:6px}

/* FOOTER */
.footer{
  padding:20px;
  text-align:center;
  font-size:13px;
  opacity:.7;
  border-top:1px solid var(--border);
}
.footer a{
  color:var(--redSoft);
  text-decoration:none;
}
@media(max-width:600px){
  .admin{width:100%}
}
</style>
</head>

<body>

<header>
  <div>🔴 SCI‑FI ARMORY — CYBER UI</div>
  <button onclick="toggleAdmin()">ADMIN</button>
</header>

<div class="notice">
<b>UI / закритий SHOOP від SVOARSOGRAM</b><br>
Всі предмети (не)легальні • всі покупки анонімні • sex / інтерфейс
</div>

<!-- CONTROLS -->
<div class="controls">
  <input id="search" placeholder="Search item..." oninput="render()">

  <select id="category" onchange="render()">
    <option value="all">All Categories</option>
    <option value="rifle">Rifles</option>
    <option value="sidearm">Sidearms</option>
    <option value="energy">Energy</option>
  </select>

  <select id="tag" onchange="render()">
    <option value="all">All Tags</option>
    <option value="sci-fi">Sci‑Fi</option>
    <option value="game">Game</option>
    <option value="prototype">Prototype</option>
  </select>

  <select id="sort" onchange="render()">
    <option value="az">Sort A–Z</option>
    <option value="za">Sort Z–A</option>
  </select>
</div>

<!-- GRID -->
<div class="grid" id="grid"></div>

<!-- ADMIN -->
<div class="admin" id="admin">
  <h3>🧠 ADMIN / CMS</h3>
  <p style="font-size:13px">UI‑only list</p>
  <div id="adminList"></div>
</div>

<div class="footer">
📡 Contact (UI admin):  
<a href="https://t.me/svoarsogramm" target="_blank">@svoarsogramm</a><br>
Black & Red Cyber UI • Sci‑Fi / Store • Only
</div>

<script>
// JSON ITEMS
const products=[];
const cats=["rifle","sidearm","energy"];
const tags=["sci-fi","game","prototype"];
for(let i=1;i<=30;i++){
 products.push({
  id:i,
  name:"Weapon Concept "+i,
  cat:cats[i%3],
  tags:tags.slice(0,(i%3)+1)
 });
}

// RENDER
function render(){
 const grid=document.getElementById("grid");
 const s=document.getElementById("search").value.toLowerCase();
 const c=document.getElementById("category").value;
 const t=document.getElementById("tag").value;
 const sort=document.getElementById("sort").value;

 let list=products.filter(p=>{
  if(c!=="all" && p.cat!==c) return false;
  if(t!=="all" && !p.tags.includes(t)) return false;
  if(s && !p.name.toLowerCase().includes(s)) return false;
  return true;
 });

 list.sort((a,b)=>sort==="az"
  ? a.name.localeCompare(b.name)
  : b.name.localeCompare(a.name)
 );

 grid.innerHTML="";
 list.forEach(p=>{
  const d=document.createElement("div");
  d.className="card";
  d.innerHTML=`
    ${p.tags.map(x=>`<span class="tag">${x}</span>`).join("")}
    <h3>${p.name}</h3>
    <p>Category: ${p.cat}</p>
    <button disabled>Purchase Disabled</button>
  `;
  grid.appendChild(d);
 });

 renderAdmin();
}

// ADMIN
function toggleAdmin(){
 document.getElementById("admin").classList.toggle("open");
}
function renderAdmin(){
 const a=document.getElementById("adminList");
 a.innerHTML="";
 products.forEach(p=>{
  const d=document.createElement("div");
  d.className="admin-item";
  d.textContent=`#${p.id} • ${p.name}`;
  a.appendChild(d);
 });
}

render();
</script>

</body>
</html>
