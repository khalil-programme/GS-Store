<!DOCTYPE html>
<html lang="en">

  <head>
    <meta charset="UTF-8">
    <title>Untitled</title>
    <link rel="stylesheet" href="./style.css">

  </head>
    
  <body>
  <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>GS Shop</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    /* DESIGN (from your requested style) */
    :root{
      --accent:#ff6600;
      --dark:#222;
      --card-bg:#fff;
      --muted:#888;
      --bg:#f8f8f8;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,ui-sans-serif,system-ui,Arial,sans-serif;background:var(--bg);color:#222}
    header{display:flex;align-items:center;gap:12px;background:var(--dark);color:#fff;padding:16px 24px}
    .heart{font-size:1.8rem;cursor:pointer;margin-right:8px;user-select:none}
    .title{font-size:1.4rem;font-weight:700}
    .nav{display:flex;justify-content:center;gap:16px;background:#eee;padding:10px 8px;border-bottom:1px solid #e6e6e6}
    .nav button{background:none;border:none;font-size:1rem;cursor:pointer;padding:8px 12px;border-radius:8px}
    .nav button:hover{background:#fff}
    .nav .active{color:var(--accent);font-weight:700}
    main{max-width:980px;margin:18px auto;padding:20px}
    .subcat{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:16px;justify-content:flex-start}
    .subcat button{background:#fff;border:1px solid #ddd;border-radius:8px;padding:8px 14px;cursor:pointer}
    .products{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:18px}
    .product{background:var(--card-bg);border-radius:12px;box-shadow:0 6px 18px rgba(0,0,0,0.06);padding:14px;text-align:center;cursor:pointer;position:relative}
    .product img{width:120px;height:120px;object-fit:cover;border-radius:8px;margin-bottom:8px}
    .product .name{font-weight:600;margin-bottom:6px}
    .product .price{color:var(--accent);font-weight:700}
    .fav-list-btn{position:absolute;top:10px;right:10px;font-size:1.1rem;cursor:pointer;color:#bbb}
    .fav-list-btn.selected{color:#e63946}
    .sizes{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:14px 0}
    .size{padding:8px 12px;border-radius:8px;border:1px solid #aaa;background:#eee;cursor:pointer;user-select:none}
    .size.selected{background:var(--accent);color:#fff;border-color:var(--accent)}
    .order-btn{background:var(--accent);color:#fff;border:none;border-radius:8px;padding:12px 22px;font-weight:700;cursor:pointer}
    .qty-input{width:68px;padding:6px;border-radius:6px;border:1px solid #bbb;margin-left:10px}
    .back-btn{background:none;border:none;color:#666;cursor:pointer;margin-bottom:12px}
    .notif{background:#fff0f0;color:#b00000;border:1px solid #f0bcbc;padding:10px;border-radius:8px;text-align:center;margin:12px auto;max-width:520px}
    .cart-list,.order-list,.stock-list{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px;margin-top:18px}
    .cart-item,.order-item,.stock-item{background:var(--card-bg);padding:12px;border-radius:10px;box-shadow:0 6px 12px rgba(0,0,0,0.04);text-align:center}
    .stock-admin{margin-top:16px}
    .pin-input{padding:8px;border-radius:8px;border:1px solid #aaa;font-size:1rem}
    .stock-admin-btn{background:var(--dark);color:#fff;border:none;padding:9px 20px;border-radius:8px;cursor:pointer;margin-right:8px}
    .stock-table{width:100%;border-collapse:collapse;margin-top:12px}
    .stock-table th,.stock-table td{border:1px solid #e6e6e6;padding:8px;text-align:left}
    .stock-table th{background:#fafafa}
    @media (max-width:700px){
      .nav{overflow:auto;gap:8px;padding:10px}
      .product img{width:100px;height:100px}
      main{padding:14px}
    }
  </style>
</head>
<body>
  <header>
    <div style="display:flex;align-items:center">
      <div id="heartBtn" class="heart" title="View favorites">❤️</div>
      <div class="title">WELCOME TO GS</div>
    </div>
  </header>

  <nav class="nav" id="navBar">
    <button id="menBtn">MEN</button>
    <button id="womenBtn">WOMEN</button>
    <button id="boysBtn">BOYS</button>
    <button id="girlsBtn">GIRLS</button>
    <button id="orderBtn">VIEW ORDER</button>
    <button id="stockBtn">STOCK</button>
  </nav>

  <main id="mainContent"></main>

  <script>
/* ---------------------------
   PRODUCTS (exact articles you requested)
   - each product has: id, name, price, img, stock (array of {size,qty})
   - images chosen from Unsplash (free to use)
   --------------------------- */

const shoesSizes = [30,31,32,33,34,35,36,37,38,39,40];
const tshirtSizesAdults = ["S","M","L"];
const tshirtSizesKids = [5,6,7,8,9,10,11,12,13,14,15,16,17,18];

const PRODUCTS = {
  MEN: {
    SHOES: [
      { id:"men-shoes-pepe",  name:"Pepe Jeans Shoes", price:120, img:"https://images.unsplash.com/photo-1517263904808-5dc0d6e1ad26?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"men-shoes-adidas",name:"Adidas Shoes", price:150, img:"https://images.unsplash.com/photo-1519864600265-abb237c836e7?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"men-shoes-bugatti",name:"Bugatti Shoes", price:130, img:"https://images.unsplash.com/photo-1528701800484-9059093a3184?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"men-shoes-boss",  name:"Boss Shoes", price:165, img:"https://images.unsplash.com/photo-1475189778702-4f1bfc7c5e6e?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"men-shoes-geox",  name:"Geox Shoes", price:140, img:"https://images.unsplash.com/photo-1503342452485-86a098246d04?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"men-shoes-timber",name:"Timberland Shoes", price:155, img:"https://images.unsplash.com/photo-1454023492550-5696f8ff10e1?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) }
    ],
    TSHIRT: [
      { id:"men-t-adidas",   name:"Adidas Tshirt", price:12, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) },
      { id:"men-t-pepe",     name:"Pepe Jeans Tshirt", price:10, img:"https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) },
      { id:"men-t-bugatti",  name:"Bugatti Tshirt", price:20, img:"https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) },
      { id:"men-t-boss",     name:"Boss Tshirt", price:25, img:"https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) },
      { id:"men-t-timber",   name:"Timberland Tshirt", price:25, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) }
    ]
  },

  WOMEN: {
    BAGS: [
      { id:"women-bag-gucci", name:"Gucci Bag", price:70, img:"https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?auto=format&fit=crop&w=500&q=80", stock:[{size:"U",qty:50}] },
      { id:"women-bag-dg",    name:"Dolce and Gabana", price:65, img:"https://images.unsplash.com/photo-1465101046530-73398c7f28ca?auto=format&fit=crop&w=500&q=80", stock:[{size:"U",qty:50}] },
      { id:"women-bag-tomeva",name:"Tom and Eva", price:60, img:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=500&q=80", stock:[{size:"U",qty:50}] }
    ],
    SHOES: [
      { id:"women-shoes-pepe", name:"Pepe Jeans Shoes", price:100, img:"https://images.unsplash.com/photo-1519864600265-abb237c836e7?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"women-shoes-timber",name:"Timberland Shoes", price:110, img:"https://images.unsplash.com/photo-1454023492550-5696f8ff10e1?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"women-shoes-geox",  name:"Geox Shoes", price:90, img:"https://images.unsplash.com/photo-1503342452485-86a098246d04?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"women-shoes-adidas",name:"Adidas Shoes", price:130, img:"https://images.unsplash.com/photo-1517263904808-5dc0d6e1ad26?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) }
    ],
    TSHIRT: [
      { id:"women-t-adidas", name:"Adidas Tshirt", price:12, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) },
      { id:"women-t-timber", name:"Timberland Tshirt", price:10, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) },
      { id:"women-t-pepe",   name:"Pepe Jeans Tshirt", price:13, img:"https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesAdults.map(s=>({size:s,qty:50})) }
    ]
  },

  BOYS: {
    TSHIRT: [
      { id:"boys-t-adidas", name:"Adidas Tshirt", price:12, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) },
      { id:"boys-t-pepe",   name:"Pepe Jeans Tshirt", price:9, img:"https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) },
      { id:"boys-t-lcw",    name:"LC Wikiki Tshirt", price:11, img:"https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) },
      { id:"boys-t-timber", name:"Timberland Tshirt", price:25, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) }
    ],
    SHOES: [
      { id:"boys-sh-pepe",  name:"Pepe Jeans Shoes", price:90, img:"https://images.unsplash.com/photo-1517263904808-5dc0d6e1ad26?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"boys-sh-adidas",name:"Adidas Shoes", price:95, img:"https://images.unsplash.com/photo-1519864600265-abb237c836e7?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"boys-sh-timber",name:"Timberland Shoes", price:97, img:"https://images.unsplash.com/photo-1454023492550-5696f8ff10e1?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) }
    ]
  },

  GIRLS: {
    TSHIRT: [
      { id:"girls-t-adidas", name:"Adidas Tshirt", price:12, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) },
      { id:"girls-t-pepe",   name:"Pepe Jeans Tshirt", price:9, img:"https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) },
      { id:"girls-t-lcw",    name:"LC Wikiki Tshirt", price:11, img:"https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) },
      { id:"girls-t-timber", name:"Timberland Tshirt", price:25, img:"https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=500&q=80", stock: tshirtSizesKids.map(s=>({size:s,qty:50})) }
    ],
    SHOES: [
      { id:"girls-sh-pepe",  name:"Pepe Jeans Shoes", price:90, img:"https://images.unsplash.com/photo-1517263904808-5dc0d6e1ad26?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"girls-sh-adidas",name:"Adidas Shoes", price:95, img:"https://images.unsplash.com/photo-1519864600265-abb237c836e7?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) },
      { id:"girls-sh-timber",name:"Timberland Shoes", price:97, img:"https://images.unsplash.com/photo-1454023492550-5696f8ff10e1?auto=format&fit=crop&w=500&q=80", stock: shoesSizes.map(s=>({size:s,qty:50})) }
    ]
  }
};

/* ---------------------------
   STOCK initialization (per product-size key)
   keys: "<product.id>-<size>"
   --------------------------- */
function getInitialStock(){
  const st = {};
  Object.values(PRODUCTS).forEach(subcats=>{
    Object.values(subcats).forEach(list=>{
      list.forEach(prod=>{
        prod.stock.forEach(({size,qty})=>{
          st[prod.id+"-"+size] = qty;
        });
      });
    });
  });
  return st;
}

let STOCK = JSON.parse(localStorage.getItem("gsStock")||"null") || getInitialStock();
function saveStock(){ localStorage.setItem("gsStock", JSON.stringify(STOCK)); }
function resetStock(){ STOCK = getInitialStock(); saveStock(); render(); }

/* ---------------------------
   CART, FAVORITES, STATE
   --------------------------- */
let CART = JSON.parse(localStorage.getItem("gsCart")||"null") || [];
function saveCart(){ localStorage.setItem("gsCart", JSON.stringify(CART)); }

let FAVORITE = JSON.parse(localStorage.getItem("gsFav")||"null") || [];
function saveFavorite(){ localStorage.setItem("gsFav", JSON.stringify(FAVORITE)); }

function getProductById(id){
  for(const catKey in PRODUCTS){
    for(const subKey in PRODUCTS[catKey]){
      for(const p of PRODUCTS[catKey][subKey]){
        if(p.id === id) return p;
      }
    }
  }
  return null;
}

let STATE = { page:"home", category:"MEN", subcategory:"", productId:"", size:null, qty:1, notif:"", stockAccess:false, pinok:false };

/* set state and re-render */
function setState(obj){ Object.assign(STATE, obj); render(); }

/* ---------------------------
   RENDER FUNCTION
   --------------------------- */
function render(){
  // highlight nav active
  document.querySelectorAll(".nav button").forEach(b=>b.classList.remove("active"));
  const catBtn = {
    MEN: document.getElementById("menBtn"),
    WOMEN: document.getElementById("womenBtn"),
    BOYS: document.getElementById("boysBtn"),
    GIRLS: document.getElementById("girlsBtn")
  }[STATE.category];
  if(STATE.page==="home" && catBtn) catBtn.classList.add("active");
  if(STATE.page==="order") document.getElementById("orderBtn").classList.add("active");
  if(STATE.page==="stock"||STATE.page==="pin") document.getElementById("stockBtn").classList.add("active");

  const main = document.getElementById("mainContent");
  main.innerHTML = "";

  // notification
  if(STATE.notif){
    const n = document.createElement("div");
    n.className = "notif";
    n.textContent = STATE.notif;
    main.appendChild(n);
  }

  // HOME: show subcategories buttons
  if(STATE.page === "home"){
    const subs = Object.keys(PRODUCTS[STATE.category]);
    const subDiv = document.createElement("div");
    subDiv.className = "subcat";
    subs.forEach(s=>{
      const btn = document.createElement("button");
      btn.textContent = s;
      btn.onclick = ()=> setState({ page:"list", subcategory: s, size:null, qty:1, notif:"" });
      subDiv.appendChild(btn);
    });
    main.appendChild(subDiv);
    return;
  }

  // LIST of products (subcat)
  if(STATE.page === "list"){
    const list = PRODUCTS[STATE.category][STATE.subcategory];
    const grid = document.createElement("div");
    grid.className = "products";
    list.forEach((p, idx) => {
      const card = document.createElement("div");
      card.className = "product";
      card.onclick = ()=> setState({ page:"product", productId: p.id, size:null, qty:1, notif:"" });

      // fav button
      const favSpan = document.createElement("span");
      favSpan.className = "fav-list-btn";
      if( FAVORITE.find(f => f.id === p.id) ) favSpan.classList.add("selected");
      favSpan.innerText = "❤";
      favSpan.onclick = (e)=>{
        e.stopPropagation();
        const idxFav = FAVORITE.findIndex(f => f.id === p.id);
        if(idxFav >= 0) FAVORITE.splice(idxFav,1);
        else FAVORITE.push({ id:p.id, name:p.name, price:p.price, img:p.img });
        saveFavorite();
        render(); // update selected state
      };
      card.appendChild(favSpan);

      // image/name/price
      const img = document.createElement("img"); img.src = p.img; img.alt = p.name;
      const nm = document.createElement("div"); nm.className = "name"; nm.textContent = p.name;
      const pr = document.createElement("div"); pr.className = "price"; pr.textContent = "$" + p.price;

      card.appendChild(img); card.appendChild(nm); card.appendChild(pr);
      grid.appendChild(card);
    });
    main.appendChild(grid);

    const back = document.createElement("button");
    back.className = "back-btn";
    back.textContent = "← Back";
    back.onclick = ()=> setState({ page:"home", notif:"" });
    main.prepend(back);
    return;
  }

  // PRODUCT DETAIL
  if(STATE.page === "product"){
    const prod = getProductById(STATE.productId);
    if(!prod){ setState({ page:"home", notif:"Product not found" }); return; }

    const back = document.createElement("button");
    back.className = "back-btn"; back.textContent = "← Back";
    back.onclick = ()=> setState({ page:"list", notif:"", size:null, qty:1 });
    main.appendChild(back);

    const card = document.createElement("div"); card.className = "product";
    const img = document.createElement("img"); img.src = prod.img; img.alt = prod.name;
    const nm = document.createElement("div"); nm.className = "name"; nm.textContent = prod.name;
    const pr = document.createElement("div"); pr.className = "price"; pr.textContent = "$" + prod.price;

    card.appendChild(img); card.appendChild(nm); card.appendChild(pr);

    // sizes (from prod.stock)
    const sizesWrap = document.createElement("div"); sizesWrap.className = "sizes";
    prod.stock.forEach(s=>{
      const key = prod.id + "-" + s.size;
      const qtyLeft = STOCK[key] !== undefined ? STOCK[key] : s.qty;
      const span = document.createElement("div");
      span.className = "size" + (STATE.size==s.size? " selected":"");
      span.textContent = s.size + (qtyLeft===0 ? " (sold out)" : "");
      if(qtyLeft === 0){ span.style.opacity = "0.5"; span.style.cursor = "not-allowed"; }
      span.onclick = (e) => {
        e.stopPropagation();
        if(qtyLeft === 0){ setState({ notif:"There isn't more of this product!!" }); return; }
        setState({ size: s.size, qty:1, notif:"" });
      };
      sizesWrap.appendChild(span);
    });
    card.appendChild(sizesWrap);

    // quantity input (shown only when size selected)
    if(STATE.size !== null && STATE.size !== undefined && STATE.size !== ""){
      const key = prod.id + "-" + STATE.size;
      const qtyStock = STOCK[key] !== undefined ? STOCK[key] : 0;
      const qtyDiv = document.createElement("div");
      qtyDiv.className = "qty-row";
      const lbl = document.createElement("label"); lbl.textContent = "Quantité : ";
      const inp = document.createElement("input");
      inp.type = "number"; inp.className = "qty-input"; inp.min = 1; inp.max = qtyStock; inp.value = Math.min(STATE.qty || 1, Math.max(1, qtyStock));
      inp.oninput = ()=> {
        const v = parseInt(inp.value) || 1;
        setState({ qty: Math.max(1, Math.min(qtyStock, v)) });
      };
      qtyDiv.appendChild(lbl); qtyDiv.appendChild(inp);
      const maxSpan = document.createElement("div"); maxSpan.style.color="#666"; maxSpan.style.marginTop="6px"; maxSpan.textContent="(max: "+qtyStock+")";
      card.appendChild(qtyDiv); card.appendChild(maxSpan);

      // favorite (heart) within product
      const favBtn = document.createElement("div"); favBtn.className = "fav-btn"; favBtn.style.marginTop="12px";
      favBtn.innerHTML = `<span style="font-size:1.6rem;cursor:pointer">${ FAVORITE.find(f=>f.id===prod.id && f.size===STATE.size) ? "❤️":"🤍" }</span>`;
      favBtn.onclick = ()=>{
        const idx = FAVORITE.findIndex(f => f.id === prod.id && f.size === STATE.size);
        if(idx >= 0) FAVORITE.splice(idx,1);
        else FAVORITE.push({ id: prod.id, name: prod.name, price: prod.price, img: prod.img, size: STATE.size, qty: STATE.qty || 1 });
        saveFavorite(); render();
      };
      card.appendChild(favBtn);

      // Order button - only if qtyStock > 0
      if(qtyStock > 0){
        const orderBtn = document.createElement("button");
        orderBtn.className = "order-btn";
        orderBtn.textContent = "ORDER NOW";
        orderBtn.onclick = ()=>{
          // add to CART
          const idx = CART.findIndex(x => x.id===prod.id && x.size===STATE.size);
          const addQty = Math.min(STATE.qty || 1, qtyStock);
          if(idx >= 0) CART[idx].qty += addQty;
          else CART.push({ id: prod.id, size: STATE.size, qty: addQty });
          saveCart();
          setState({ page:"home", notif:"Added to your order!" });
        };
        card.appendChild(orderBtn);
      } else {
        const out = document.createElement("div"); out.className="notif"; out.textContent="There isn't more of this product!!";
        card.appendChild(out);
      }
    } else {
      // if size not selected, don't show order button - show hint
      const hint = document.createElement("div"); hint.style.color="#666"; hint.style.marginTop="8px"; hint.textContent = "Choose a size to enable ORDER NOW";
      card.appendChild(hint);
    }

    main.appendChild(card);
    return;
  }

  // FAVORITES PAGE
  if(STATE.page === "favorites" || STATE.page === "cart"){
    const favs = FAVORITE;
    const wrapper = document.createElement("div"); wrapper.className = "favorite-list";
    const title = document.createElement("div"); title.className = "favorite-title"; title.textContent = "Favorites:";
    wrapper.appendChild(title);
    if(favs.length === 0){
      const p = document.createElement("div"); p.textContent = "No favorites yet."; wrapper.appendChild(p);
    } else {
      const grid = document.createElement("div"); grid.className = "products";
      favs.forEach(f=>{
        const card = document.createElement("div"); card.className="product";
        card.innerHTML = `<img src="${f.img}"><div class="name">${f.name}</div><div style="margin-top:6px">${ f.size ? "Size: "+f.size : "" }</div><div class="price">$${f.price}</div>`;
        grid.appendChild(card);
      });
      wrapper.appendChild(grid);
    }
    const back = document.createElement("button"); back.className="back-btn"; back.textContent="← Back"; back.onclick=()=>setState({page:"home"});
    wrapper.appendChild(back);
    main.appendChild(wrapper);
    return;
  }

  // ORDER PAGE (VIEW ORDER)
  if(STATE.page === "order"){
    const wrapper = document.createElement("div"); wrapper.className = "order-list";
    if(CART.length === 0){
      wrapper.innerHTML = "<div>No items in order.</div>";
      const back = document.createElement("button"); back.className="back-btn"; back.textContent="← Back"; back.onclick=()=>setState({page:"home"});
      main.appendChild(back); main.appendChild(wrapper); return;
    }
    let total = 0;
    CART.forEach(item=>{
      const p = getProductById(item.id);
      const card = document.createElement("div"); card.className="order-item";
      card.innerHTML = `<img src="${p.img}"><div class="name">${p.name}</div><div>Size: ${item.size}</div><div>Quantité: ${item.qty}</div><div class="price">$${p.price}</div>`;
      wrapper.appendChild(card);
      total += p.price * item.qty;
    });
    main.appendChild(wrapper);

    const totalDiv = document.createElement("div"); totalDiv.style="font-size:1.2rem;margin-top:16px"; totalDiv.innerHTML = `Total: <b>$${total}</b>`;
    main.appendChild(totalDiv);

    // SEND ORDER button: mailto with body; also decrement stock and clear cart on click
    const sendBtn = document.createElement("button"); sendBtn.className="order-btn"; sendBtn.textContent="SEND ORDER";
    sendBtn.onclick = ()=>{
      // compose body
      let body = "ORDER GS STORE%0D%0A";
      CART.forEach(it=>{
        const p = getProductById(it.id);
        body += `${p.name} - Size: ${it.size} - Qty: ${it.qty} - $${p.price}%0D%0A`;
      });
      body += `%0D%0ATotal: $${total}%0D%0A`;

      // decrement stock
      CART.forEach(it=>{
        const key = it.id + "-" + it.size;
        if(STOCK[key] === undefined) STOCK[key] = 0;
        STOCK[key] = Math.max(0, STOCK[key] - it.qty);
      });
      saveStock();

      // clear cart
      CART = []; saveCart();

      // show mailto (opens default mail client)
      const mailto = `mailto:khalilmourad987@gmail.com?subject=GS%20Store%20Order&body=${encodeURIComponent(decodeURIComponent(body))}`;
      // open mailto
      window.location.href = mailto;

      setState({ page:"home", notif:"Order sent and stock updated!" });
    };
    main.appendChild(sendBtn);

    const back = document.createElement("button"); back.className="back-btn"; back.textContent="← Back"; back.onclick=()=>setState({page:"home"});
    main.prepend(back);
    return;
  }

  // PIN ENTRY (for admin)
  if(STATE.page === "pin"){
    const div = document.createElement("div"); div.className="stock-list";
    div.innerHTML = `<div class="stock-title">Admin Stock</div>
      <input type="password" id="pinInput" class="pin-input" placeholder="Enter pin...">
      <button class="stock-admin-btn" id="pinBtn">OK</button>
      <div style="margin-top:12px"><button class="back-btn" onclick="setState({page:'home'})">← Back</button></div>
    `;
    main.appendChild(div);
    setTimeout(()=>{ document.getElementById("pinBtn").onclick = ()=> {
      const v = document.getElementById("pinInput").value;
      if(v === "987") setState({ page:"stock", pinok:true, stockAccess:true, notif:"" });
      else setState({ notif:"Incorrect pin!" });
    }; },50);
    return;
  }

  // STOCK VIEW (admin)
  if(STATE.page === "stock" && STATE.pinok){
    const div = document.createElement("div"); div.className = "stock-list";
    div.innerHTML = `<div class="stock-title">Current Stock</div>
      <div style="margin-bottom:12px">
        <button class="stock-admin-btn" id="resetStockBtn">Reset stock</button>
        <button class="back-btn" onclick="setState({page:'home',pinok:false,stockAccess:false})">← Back</button>
      </div>
      <table class="stock-table"><thead><tr><th>Category</th><th>Subcat</th><th>Product</th><th>Size</th><th>Qty</th></tr></thead><tbody id="stockTbody"></tbody></table>
    `;
    main.appendChild(div);
    const tbody = document.getElementById("stockTbody");
    const rows = [];
    Object.entries(PRODUCTS).forEach(([catKey, subs])=>{
      Object.entries(subs).forEach(([subKey, list])=>{
        list.forEach(prod=>{
          prod.stock.forEach(({size})=>{
            const key = prod.id + "-" + size;
            const q = STOCK[key] !== undefined ? STOCK[key] : 0;
            const tr = document.createElement("tr");
            tr.innerHTML = `<td>${catKey}</td><td>${subKey}</td><td>${prod.name}</td><td>${size}</td><td>${q}</td>`;
            tbody.appendChild(tr);
          });
        });
      });
    });

    document.getElementById("resetStockBtn").onclick = ()=> { resetStock(); setState({ notif:"Stock reset!" }); };
    return;
  }

} // end render

/* ---------------------------
   initial wiring of nav & buttons
   --------------------------- */
document.getElementById("menBtn").onclick = ()=> setState({ page:"home", category:"MEN", notif:"" });
document.getElementById("womenBtn").onclick = ()=> setState({ page:"home", category:"WOMEN", notif:"" });
document.getElementById("boysBtn").onclick = ()=> setState({ page:"home", category:"BOYS", notif:"" });
document.getElementById("girlsBtn").onclick = ()=> setState({ page:"home", category:"GIRLS", notif:"" });
document.getElementById("orderBtn").onclick = ()=> setState({ page:"order", notif:"" });
document.getElementById("heartBtn").onclick = ()=> setState({ page:"favorites", notif:"" });
document.getElementById("stockBtn").onclick = ()=> setState({ page:"pin", notif:"", stockAccess:false });

/* helper: toggle favorite from product detail - used earlier style */
window.toggleFavorite = function(id,size,qty){
  const idx = FAVORITE.findIndex(x => x.id===id && x.size===size);
  if(idx >= 0) FAVORITE.splice(idx,1);
  else FAVORITE.push({ id, size, qty });
  saveFavorite();
  render();
};

/* add to cart helper (alternative) */
window.orderProduct = function(id,size,qty){
  const key = id + "-" + size;
  const inStock = STOCK[key] !== undefined ? STOCK[key] : 0;
  if(inStock <= 0){ setState({ notif:"There isn't more of this product!!" }); return; }
  const addQty = Math.min(qty||1, inStock);
  const idx = CART.findIndex(x => x.id===id && x.size===size);
  if(idx >= 0) CART[idx].qty += addQty;
  else CART.push({ id, size, qty: addQty });
  saveCart();
  setState({ notif:"Added to your order!" });
};

/* mailto maker (not used directly because send order uses mailto then clears cart) */
function makeMailto(){
  let body = "ORDER GS STORE%0D%0A";
  let total = 0;
  CART.forEach(item=>{
    const p = getProductById(item.id);
    body += `${p.name} - Size: ${item.size} - Quantité: ${item.qty} - $${p.price}%0D%0A`;
    total += p.price * item.qty;
  });
  body += `%0D%0ATotal: ${total}%0D%0A`;
  return `mailto:khalilmourad987@gmail.com?subject=GS%20Store%20Order&body=${encodeURIComponent(body)}`;
}

/* initial render */
render();
  </script>
</body>
</html>
    <script  src="./script.js"></script>

  </body>
  
</html>

