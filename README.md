<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GG STORE PRO</title>

<style>
html,body{
margin:0;
padding:0;
width:100%;
height:100%;
background:#120018;
font-family:Arial;
color:white;
}

/* TOPO */
header{
position:fixed;
top:0;
left:0;
width:100%;
height:60px;
background:#1d002b;
display:flex;
align-items:center;
padding:10px;
box-sizing:border-box;
border-bottom:2px solid #a855f7;
z-index:10;
}

header input{
width:100%;
padding:10px;
border:none;
border-radius:10px;
}

/* CONTEÚDO */
main{
padding:70px 10px 90px;
}

/* GRID */
.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
gap:10px;
}

.card{
background:#240033;
padding:10px;
border-radius:12px;
border:1px solid #a855f7;
}

/* BOTÃO */
button{
width:100%;
padding:10px;
border:none;
border-radius:10px;
background:#a855f7;
color:white;
font-weight:bold;
}

/* MENU */
nav{
position:fixed;
bottom:0;
left:0;
width:100%;
height:60px;
background:#1d002b;
display:flex;
justify-content:space-around;
align-items:center;
border-top:2px solid #a855f7;
}

nav button{
background:none;
font-size:14px;
}

/* PÁGINAS */
.page{display:none;}
.active{display:block;}

/* PRODUTO */
.box{
background:#240033;
padding:15px;
border-radius:12px;
border:1px solid #a855f7;
}

.price{
color:#c084fc;
font-weight:bold;
}
</style>
</head>

<body>

<header>
<input id="search" onkeyup="render()" placeholder="Buscar produtos...">
</header>

<main>

<!-- HOME -->
<div id="home" class="page active">
<div class="grid" id="grid"></div>
</div>

<!-- PRODUTO -->
<div id="product" class="page">
<div class="box" id="productView"></div>
</div>

<!-- CARRINHO -->
<div id="cart" class="page">
<h2>Carrinho</h2>
<div id="cartList"></div>
<h3 id="total"></h3>
<button onclick="finish()">Finalizar WhatsApp</button>
</div>

</main>

<!-- MENU -->
<nav>
<button onclick="show('home')">🏠 Home</button>
<button onclick="show('cart')">🛒 Carrinho</button>
</nav>

<script>

let products = JSON.parse(localStorage.getItem("products")) || [
{name:"Skin Free Fire", price:10},
{name:"Conta FF Vip", price:25},
{name:"Diamantes", price:50}
];

let cart = [];

/* MUDAR PÁGINA */
function show(page){
document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
document.getElementById(page).classList.add("active");

if(page==="cart") renderCart();
}

/* HOME */
function render(){
let grid = document.getElementById("grid");
let s = document.getElementById("search").value.toLowerCase();

grid.innerHTML="";

products.forEach((p,i)=>{
if(p.name.toLowerCase().includes(s)){
grid.innerHTML += `
<div class="card" onclick="openProduct(${i})">
<h4>${p.name}</h4>
<p class="price">R$ ${p.price}</p>
</div>`;
}
});
}

/* PRODUTO */
function openProduct(i){
let p = products[i];

document.getElementById("productView").innerHTML = `
<h2>${p.name}</h2>
<p class="price">R$ ${p.price}</p>
<button onclick="add(${i})">Adicionar ao carrinho</button>
`;

show("product");
}

/* CARRINHO */
function add(i){
cart.push(products[i]);
alert("Adicionado ao carrinho!");
}

/* RENDER CARRINHO */
function renderCart(){
let div = document.getElementById("cartList");
div.innerHTML="";

let total=0;

cart.forEach(p=>{
div.innerHTML += `<p>${p.name} - R$ ${p.price}</p>`;
total += Number(p.price);
});

document.getElementById("total").innerText="Total: R$ "+total;
}

/* FINALIZAR */
function finish(){
let msg="Pedido:%0A";

cart.forEach(p=>{
msg += p.name+" - R$ "+p.price+"%0A";
});

let total = cart.reduce((a,b)=>a+Number(b.price),0);
msg += "%0ATotal: R$ "+total;

let phone = prompt("WhatsApp com DDD:");
window.open("https://wa.me/55"+phone+"?text="+msg);
}

render();

</script>

</body>
</html>
