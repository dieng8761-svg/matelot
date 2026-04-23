html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Ma Boutique</title>

<style>
body{
  font-family:Arial;
  background:#f4f4f4;
  text-align:center;
}

h1{
  background:black;
  color:white;
  padding:15px;
}

.product{
  background:white;
  margin:15px auto;
  padding:15px;
  width:300px;
  border-radius:10px;
  box-shadow:0 0 10px #ccc;
}

button{
  background:green;
  color:white;
  padding:10px;
  border:none;
  border-radius:8px;
  cursor:pointer;
}

.admin{
  margin:30px auto;
  background:white;
  padding:15px;
  width:320px;
  border-radius:10px;
}

input{
  padding:10px;
  margin:5px;
  width:90%;
}
</style>
</head>

<body>

<h1>🛒 Ma Boutique en ligne</h1>

<!-- PRODUITS -->
<div id="products"></div>

<!-- ADMIN SIMPLE -->
<div class="admin">
<h3>⚙️ Ajouter un produit</h3>

<input id="name" placeholder="Nom produit">
<input id="price" placeholder="Prix">

<button onclick="addProduct()">Ajouter produit</button>
</div>

<!-- PAIEMENT -->
<h3>💳 Paiement</h3>
<p>Orange Money : 77 697 68 06</p>
<p>Wave : 77 697 68 06</p>
<p>Après paiement, envoyez sur WhatsApp</p>

<script>

// récupérer produits
let products = JSON.parse(localStorage.getItem("products")) || [];

// afficher produits
function loadProducts(){
  let box = document.getElementById("products");
  box.innerHTML = "";

  products.forEach((p,i)=>{
    box.innerHTML += `
      <div class="product">
        <h3>${p.name}</h3>
        <p>${p.price} FCFA</p>

        <button onclick="order('${p.name}',${p.price})">
          Commander
        </button>
      </div>
    `;
  });
}

// ajouter produit
function addProduct(){
  let name = document.getElementById("name").value;
  let price = document.getElementById("price").value;

  if(name=="" || price==""){
    alert("Remplis tous les champs");
    return;
  }

  products.push({name:name, price:price});
  localStorage.setItem("products", JSON.stringify(products));

  loadProducts();
  alert("Produit ajouté !");
}

// commande WhatsApp
function order(name,price){
  let number = "221776976806";

  let msg = `Bonjour, je veux commander :
Produit: ${name}
Prix: ${price} FCFA`;

  let url = "https://wa.me/" + number + "?text=" + encodeURIComponent(msg);
  window.open(url,"_blank");
}

loadProducts();

</script>

</body>
</html>
