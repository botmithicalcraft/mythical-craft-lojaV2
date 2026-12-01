
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MYTHICAL CRAFT | Loja Oficial</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#080808;
 color:white;
 font-family:Arial,sans-serif;
}
header{
 background:#101010;
 text-align:center;
 padding:32px 12px;
 border-bottom:2px solid #a00000;
}
header h1{
 font-size:30px;
 letter-spacing:3px;
 margin:0;
}
header p{color:#888;margin-bottom:0}
.hero{text-align:center;padding:40px 15px}
.hero h2{font-size:25px}
.hero p{color:#999}
main{max-width:850px;margin:auto;padding:15px}
.kit{
 background:#141414;
 border:1px solid #292929;
 border-radius:13px;
 padding:20px;
 margin-bottom:22px;
}
.kit h3{font-size:22px;margin-top:0}
.price{
 color:#ff3333;
 font-size:27px;
 font-weight:bold;
 margin:15px 0;
}
button,.discord{
 display:block;
 width:100%;
 padding:14px;
 background:#a90000;
 color:white;
 border:0;
 border-radius:8px;
 font-size:15px;
 font-weight:bold;
 text-align:center;
 text-decoration:none;
 cursor:pointer;
 margin-top:12px;
}
button:hover,.discord:hover{background:#d00000}
.details{
 display:none;
 background:#1c1c1c;
 padding:15px;
 border-radius:9px;
 margin-top:15px;
}
.details.open{display:block}
.items{
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:9px;
 margin:15px 0;
}
.item{
 background:#292929;
 padding:12px 4px;
 text-align:center;
 border-radius:8px;
 font-size:12px;
}
.item img{
 width:38px;
 height:38px;
 object-fit:contain;
 image-rendering:pixelated;
 display:block;
 margin:0 auto 7px;
}
.pix{
 display:none;
 background:#101010;
 border:1px solid #333;
 padding:15px;
 border-radius:9px;
 margin-top:15px;
}
.pix.open{display:block}
.pixkey{
 background:#252525;
 padding:13px;
 border-radius:7px;
 text-align:center;
 color:#aaa;
 overflow-wrap:anywhere;
}
.howto{
 background:#1c1c1c;
 padding:14px;
 border-radius:9px;
 margin-top:15px;
 line-height:1.8;
}
.small{
 color:#999;
 font-size:12px;
 text-align:center;
}
.discord{background:#5865F2}
.discord:hover{background:#4752c4}
footer{
 text-align:center;
 color:#777;
 padding:25px;
 border-top:1px solid #222;
 margin-top:30px;
}
</style>
</head>

<body>

<header>
<h1>MYTHICAL CRAFT</h1>
<p>LOJA OFICIAL</p>
</header>

<section class="hero">
<h2>ESCOLHA SEU KIT</h2>
<p>Prepare-se para dominar a anarquia!</p>
</section>

<main>

<section class="kit">
<h3>💎 KIT DIAMANTE</h3>
<p>Equipamentos completos de diamante.</p>
<div class="price">R$ 2,00</div>

<button onclick="toggle('diamante')">VER KIT</button>

<div class="details" id="diamante">
<h3>CONTEÚDO DO KIT</h3>

<div class="items">
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_helmet.png">Capacete</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_chestplate.png">Peitoral</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_leggings.png">Calça</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_boots.png">Botas</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_sword.png">Espada</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_pickaxe.png">Picareta</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_axe.png">Machado</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_shovel.png">Pá</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/diamond_hoe.png">Enxada</div>
</div>

<p>🍎 2 packs de maçãs douradas (128 unidades).</p>

<button onclick="buy('pixdiamante')">COMPRAR KIT</button>

<div class="pix" id="pixdiamante">
<h3>💳 PAGAMENTO VIA PIX</h3>
<div class="price">R$ 2,00</div>
<p>Chave PIX:</p>
<div class="pixkey">CHAVE PIX SERÁ ADICIONADA AQUI</div>

<div class="howto">
<strong>📦 COMO RESGATAR SEU KIT</strong><br>
1. Abra um ticket no servidor do Discord.<br>
2. Envie o comprovante do PIX.<br>
3. Informe seu nick do Minecraft para não ter engano.<br>
4. Nossa equipe fará a entrega do seu kit!
</div>

<a class="discord" href="https://discord.gg/2ZNEsR5f5M" target="_blank" rel="noopener">ENTRAR NO DISCORD</a>
</div>
</div>
</section>

<section class="kit">
<h3>🔥 KIT NETHERITE</h3>
<p>Equipamentos completos de netherite.</p>
<div class="price">R$ 5,00</div>

<button onclick="toggle('netherite')">VER KIT</button>

<div class="details" id="netherite">
<h3>CONTEÚDO DO KIT</h3>

<div class="items">
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_helmet.png">Capacete</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_chestplate.png">Peitoral</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_leggings.png">Calça</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_boots.png">Botas</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_sword.png">Espada</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_pickaxe.png">Picareta</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_axe.png">Machado</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_shovel.png">Pá</div>
<div class="item"><img src="https://mcasset.cloud/1.21.4/assets/minecraft/textures/item/netherite_hoe.png">Enxada</div>
</div>

<p>🍎 2 packs de maçãs douradas (128 unidades).</p>

<button onclick="buy('pixnetherite')">COMPRAR KIT</button>

<div class="pix" id="pixnetherite">
<h3>💳 PAGAMENTO VIA PIX</h3>
<div class="price">R$ 5,00</div>
<p>Chave PIX:</p>
<div class="pixkey">CHAVE PIX SERÁ ADICIONADA AQUI</div>

<div class="howto">
<strong>📦 COMO RESGATAR SEU KIT</strong><br>
1. Abra um ticket no servidor do Discord.<br>
2. Envie o comprovante do PIX.<br>
3. Informe seu nick do Minecraft para não ter engano.<br>
4. Nossa equipe fará a entrega do seu kit!
</div>

<a class="discord" href="https://discord.gg/2ZNEsR5f5M" target="_blank" rel="noopener">ENTRAR NO DISCORD</a>
</div>
</div>
</section>

<p class="small">Os encantamentos não estão incluídos.</p>

</main>

<footer>
MYTHICAL CRAFT © 2026<br>
Todos os direitos reservados.
</footer>

<script>
function toggle(id){
 document.getElementById(id).classList.toggle('open');
}
function buy(id){
 document.getElementById(id).classList.add('open');
 document.getElementById(id).scrollIntoView({
  behavior:'smooth',
  block:'center'
 });
}
</script>

</body>
</html>
