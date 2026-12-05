
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nissan Patrol Parts | Сэлбэгийн агуулах</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f3f5f8;color:#202936}
header{background:#111827;color:white;padding:18px 5%;display:flex;align-items:center;justify-content:space-between;gap:15px;flex-wrap:wrap}
.logo{display:flex;align-items:center;gap:12px}
.logo img{width:55px;height:55px;object-fit:contain;border-radius:10px;background:white}
.logo h2{font-size:21px}
.logo small{color:#aab4c3}
.header-label{background:#dc2626;padding:9px 15px;border-radius:7px;font-weight:bold}
.hero{background:linear-gradient(120deg,#111827,#374151);color:white;padding:48px 5%}
.hero h1{font-size:34px;margin-bottom:12px}
.hero p{color:#d1d5db;max-width:650px;line-height:1.6}
.container{width:90%;max-width:1250px;margin:25px auto}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin-bottom:25px}
.stat{background:white;padding:20px;border-radius:12px;box-shadow:0 3px 12px #0000000a}
.stat small{color:#7b8492}
.stat h2{font-size:24px;margin-top:9px;color:#111827}
.toolbar{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:20px}
input,select,textarea{padding:12px;border:1px solid #d5dbe3;border-radius:8px;font-size:14px;outline:none;background:white;font-family:Arial}
input:focus,select:focus,textarea:focus{border-color:#dc2626}
#search{flex:1;min-width:200px}
button{border:none;border-radius:8px;padding:12px 17px;cursor:pointer;font-weight:bold;font-size:14px}
.primary{background:#dc2626;color:white}
.primary:hover{background:#b91c1c}
.model-buttons{display:flex;gap:8px;flex-wrap:wrap}
.model-btn{background:#e5e7eb;color:#222;border:2px solid transparent;min-width:76px}
.model-btn:hover{background:#d1d5db}
.model-btn.active{background:#dc2626;color:white;border-color:#b91c1c}
.secondary{background:#e5e7eb;color:#222}
.danger{background:#fee2e2;color:#b91c1c}
.section-title{display:flex;justify-content:space-between;align-items:center;margin:25px 0 15px;gap:10px}
.section-title h2{font-size:21px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.card{background:white;border-radius:13px;overflow:hidden;box-shadow:0 3px 12px #0000000c;border:1px solid #edf0f4}
.part-image{width:100%;height:180px;background:#eef1f5;display:flex;justify-content:center;align-items:center;font-size:65px;overflow:hidden}
.part-image img{width:100%;height:100%;object-fit:cover}
.card-body{padding:17px}
.card h3{font-size:18px;margin-bottom:7px}
.english{font-size:12px;color:#8993a1;margin-bottom:10px}
.oem{font-size:13px;color:#657080;margin-bottom:8px}
.tags{display:flex;gap:7px;flex-wrap:wrap;margin:10px 0}
.tag{background:#eef2f7;color:#475569;padding:5px 9px;border-radius:5px;font-size:11px}
.stock{font-size:13px;margin:12px 0;color:#475569}
.part-price{color:#dc2626;font-size:22px;font-weight:900;margin:12px 0 4px}
.part-price small{display:block;font-size:11px;color:#84909d;font-weight:normal}
.part-total{color:#198754;font-size:13px;font-weight:bold;margin-bottom:12px}
.card-actions{display:flex;gap:7px;flex-wrap:wrap;align-items:center}
.card-actions button{padding:8px 11px;font-size:12px}
.qty-control{display:flex;align-items:center;gap:8px;margin-right:auto}
.qty-control button{padding:7px 11px}
.empty{grid-column:1/-1;text-align:center;padding:45px;background:white;border-radius:12px;color:#777}
.modal{display:none;position:fixed;inset:0;background:#0009;z-index:10;justify-content:center;align-items:center;padding:15px}
.modal-content{background:white;width:100%;max-width:480px;max-height:90vh;overflow:auto;padding:25px;border-radius:14px}
.modal-content h2{margin-bottom:20px}
.form-group{margin-bottom:13px}
.form-group label{display:block;font-size:13px;font-weight:bold;margin-bottom:6px}
.form-group input,.form-group select,.form-group textarea{width:100%}
.form-group textarea{min-height:85px;resize:vertical}
.form-actions{display:flex;gap:10px;margin-top:20px}
.form-actions button{flex:1}
.close-row{text-align:right}
.close{background:#eee;padding:6px 10px}
footer{background:#111827;color:#cbd5e1;text-align:center;padding:25px;margin-top:45px;font-size:13px}

/* ЗАСВАР ҮЙЛЧИЛГЭЭНИЙ ШИНЭ ЗАГВАР */
.repair-section{
  margin-top:45px;
  background:white;
  border-radius:14px;
  padding:22px;
  box-shadow:0 3px 12px #0000000a;
}
.repair-header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:20px;
}
.repair-header h2{font-size:22px;color:#111827}
.repair-description{color:#7b8492;font-size:13px;margin-top:7px}
.repair-stats{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin-bottom:20px;
}
.repair-stat{
  background:#f3f5f8;
  padding:16px;
  border-radius:10px;
}
.repair-stat small{color:#778293}
.repair-stat h3{font-size:22px;margin-top:8px;color:#111827}
.repair-toolbar{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin-bottom:18px;
}
.repair-toolbar input,.repair-toolbar select{flex:1;min-width:150px}
.repair-list{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:15px;
}
.repair-card{
  border:1px solid #e5e7eb;
  border-radius:12px;
  overflow:hidden;
  background:white;
}
.repair-card-top{
  background:#111827;
  color:white;
  padding:15px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:10px;
}
.repair-card-top h3{font-size:16px}
.repair-date{
  background:#dc2626;
  padding:6px 9px;
  border-radius:6px;
  font-size:12px;
  white-space:nowrap;
}
.repair-card-body{padding:16px}
.repair-info{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:13px;
  margin-bottom:15px;
}
.repair-info small{display:block;color:#8a94a3;font-size:11px;margin-bottom:5px}
.repair-info strong{font-size:13px;overflow-wrap:anywhere}
.repair-detail{
  background:#f3f5f8;
  padding:12px;
  border-radius:8px;
  margin-bottom:10px;
  font-size:13px;
  line-height:1.6;
}
.repair-detail strong{color:#111827}
.repair-cost{
  color:#dc2626;
  font-weight:bold;
  font-size:17px;
  margin:12px 0;
}
.repair-actions{display:flex;gap:8px;margin-top:12px}
.repair-actions button{font-size:12px;padding:9px 12px}
.repair-empty{
  grid-column:1/-1;
  text-align:center;
  padding:40px 15px;
  background:#f3f5f8;
  border-radius:10px;
  color:#7b8492;
  line-height:1.7;
}
.repair-badge{
  display:inline-block;
  background:#fee2e2;
  color:#b91c1c;
  border-radius:5px;
  padding:5px 8px;
  font-size:11px;
  margin-top:5px;
}
@media(max-width:900px){
  .grid{grid-template-columns:repeat(2,1fr)}
  .stats{grid-template-columns:repeat(2,1fr)}
  .repair-list{grid-template-columns:1fr}
}
@media(max-width:580px){
  .grid{grid-template-columns:1fr}
  .hero h1{font-size:27px}
  .container{width:94%}
  .stats{gap:9px}
  .stat{padding:14px}
  .stat h2{font-size:19px}
  .repair-section{padding:14px}
  .repair-stats{grid-template-columns:1fr 1fr}
  .repair-stat:last-child{grid-column:1/-1}
  .repair-info{gap:10px}
}
</style>
</head>

<body>

<header>
  <div class="logo">
    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHU9aZ8bHyOkGUSzd_puePYATYUyyIoPYnqDypQMRt3E4LUdaJXEF4W0dw&s=10">
    <div>
      <h2>PATROL PARTS</h2>
      <small>Nissan Patrol сэлбэгийн агуулах</small>
    </div>
  </div>
  <div class="header-label">Y60 / Y61 / Y62</div>
</header>

<section class="hero">
  <h1>Nissan Patrol сэлбэгийн бүртгэл</h1>
  <p>Сэлбэгийн нэр, OEM дугаар, үнэ болон үлдэгдлийг нэг дороос удирдах систем.</p>
</section>

<main class="container">

  <section class="stats">
    <div class="stat">
      <small>Нийт сэлбэгийн төрөл</small>
      <h2 id="totalTypes">0</h2>
    </div>
    <div class="stat">
      <small>Нийт үлдэгдэл</small>
      <h2 id="totalStock">0</h2>
    </div>
    <div class="stat">
      <small>Дууссан сэлбэг</small>
      <h2 id="outStock">0</h2>
    </div>
    <div class="stat">
      <small>Агуулахын нийт үнэ</small>
      <h2 id="totalValue">0 ₮</h2>
    </div>
  </section>

  <div class="toolbar">
    <input id="search" type="search" placeholder="Сэлбэгийн нэр, OEM кодоор хайх...">
    <div class="model-buttons" aria-label="Машины загвар сонгох">
      <button type="button" class="model-btn active" data-model="all" onclick="filterModel('all')">Бүгд</button>
      <button type="button" class="model-btn" data-model="Y60" onclick="filterModel('Y60')">Y60</button>
      <button type="button" class="model-btn" data-model="Y61" onclick="filterModel('Y61')">Y61</button>
      <button type="button" class="model-btn" data-model="Y62" onclick="filterModel('Y62')">Y62</button>
    </div>
    <select id="categoryFilter">
      <option value="all">Бүх ангилал</option>
      <option value="Хөдөлгүүр">Хөдөлгүүр</option>
      <option value="Явах эд анги">Явах эд анги</option>
      <option value="Кузов">Кузов</option>
      <option value="Салон">Салон</option>
      <option value="Цахилгаан">Цахилгаан</option>
      <option value="Бусад">Бусад</option>
    </select>
    <button class="primary" onclick="openAdd()">+ Сэлбэг нэмэх</button>
  </div>

  <div class="section-title">
    <h2>Сэлбэгийн жагсаалт</h2>
    <span id="resultCount">0 сэлбэг</span>
  </div>

  <section class="grid" id="partsGrid"></section>

  <!-- ШИНЭ ЗАСВАР ҮЙЛЧИЛГЭЭНИЙ ХЭСЭГ -->
  <section class="repair-section">

    <div class="repair-header">
      <div>
        <h2>🔧 Засвар үйлчилгээний түүх</h2>
        <p class="repair-description">
          Машин бүрийн засвар, сольсон эд анги болон ашигласан сэлбэгийг бүртгэнэ.
        </p>
      </div>
      <button class="primary" onclick="openRepairAdd()">+ Засвар бүртгэх</button>
    </div>

    <div class="repair-stats">
      <div class="repair-stat">
        <small>Нийт засварын бүртгэл</small>
        <h3 id="repairTotal">0</h3>
      </div>
      <div class="repair-stat">
        <small>Засварласан машины тоо</small>
        <h3 id="repairCars">0</h3>
      </div>
      <div class="repair-stat">
        <small>Нийт засварын төлбөр</small>
        <h3 id="repairMoney">0 ₮</h3>
      </div>
    </div>

    <div class="repair-toolbar">
      <input type="search" id="repairSearch"
        placeholder="Машин, улсын дугаар, засварын нэрээр хайх...">

      <select id="repairYear">
        <option value="all">Бүх он</option>
      </select>

      <select id="repairTypeFilter">
        <option value="all">Бүх засварын төрөл</option>
        <option value="Хөдөлгүүрийн засвар">Хөдөлгүүрийн засвар</option>
        <option value="Явах эд ангийн засвар">Явах эд ангийн засвар</option>
        <option value="Кузов засвар">Кузов засвар</option>
        <option value="Цахилгааны засвар">Цахилгааны засвар</option>
        <option value="Тос тосолгоо">Тос тосолгоо</option>
        <option value="Сэлбэг солих">Сэлбэг солих</option>
        <option value="Бусад">Бусад</option>
      </select>
    </div>

    <div class="section-title">
      <h2>Бүртгэгдсэн засварууд</h2>
      <span id="repairCount">0 бүртгэл</span>
    </div>

    <div class="repair-list" id="repairList"></div>

  </section>

</main>

<footer>
  PATROL PARTS © 2026 | Nissan Patrol Spare Parts Inventory
</footer>

<!-- СЭЛБЭГ НЭМЭХ / ЗАСАХ MODAL -->
<div class="modal" id="partModal">
  <div class="modal-content">
    <div class="close-row">
      <button class="close" onclick="closeModal()">✕</button>
    </div>

    <h2 id="modalTitle">Шинэ сэлбэг нэмэх</h2>

    <form id="partForm">
      <input type="hidden" id="editId">

      <div class="form-group">
        <label>Сэлбэгийн нэр *</label>
        <input id="name" required placeholder="Жишээ: Урд ступиц">
      </div>

      <div class="form-group">
        <label>Англи нэр</label>
        <input id="eng" placeholder="Front wheel hub">
      </div>

      <div class="form-group">
        <label>OEM дугаар</label>
        <input id="oem" placeholder="Жишээ: 40202-VC000">
      </div>

      <div class="form-group">
        <label>Машины загвар</label>
        <select id="model">
          <option value="Y60">Y60</option>
          <option value="Y61">Y61</option>
          <option value="Y62">Y62</option>
          <option value="Бусад">Бусад</option>
        </select>
      </div>

      <div class="form-group">
        <label>Ангилал</label>
        <select id="cat">
          <option value="Хөдөлгүүр">Хөдөлгүүр</option>
          <option value="Явах эд анги">Явах эд анги</option>
          <option value="Кузов">Кузов</option>
          <option value="Салон">Салон</option>
          <option value="Цахилгаан">Цахилгаан</option>
          <option value="Бусад">Бусад</option>
        </select>
      </div>

      <div class="form-group">
        <label>Тоо ширхэг *</label>
        <input id="qty" type="number" min="0" step="1" value="1" required>
      </div>

      <div class="form-group">
        <label>Нэг ширхэгийн үнэ (₮)</label>
        <input id="price" type="number" min="0" step="1" value="0">
      </div>

      <div class="form-group">
        <label>Зургийн URL</label>
        <input id="image" type="url" placeholder="https://example.com/image.jpg">
      </div>

      <div class="form-actions">
        <button type="button" class="secondary" onclick="closeModal()">Болих</button>
        <button type="submit" class="primary" id="submitBtn">Хадгалах</button>
      </div>
    </form>
  </div>
</div>

<!-- ШИНЭ ЗАСВАРЫН БҮРТГЭЛИЙН MODAL -->
<div class="modal" id="repairModal">
  <div class="modal-content">

    <div class="close-row">
      <button class="close" onclick="closeRepairModal()">✕</button>
    </div>

    <h2 id="repairModalTitle">Шинэ засвар бүртгэх</h2>

    <form id="repairForm">
      <input type="hidden" id="repairEditId">

      <div class="form-group">
        <label>Засвар хийсэн огноо *</label>
        <input type="date" id="repairDate" required>
      </div>

      <div class="form-group">
        <label>Машины марк *</label>
        <input id="repairBrand" required placeholder="Жишээ: Nissan">
      </div>

      <div class="form-group">
        <label>Машины загвар *</label>
        <select id="repairModel" required>
          <option value="Patrol Y60">Patrol Y60</option>
          <option value="Patrol Y61">Patrol Y61</option>
          <option value="Patrol Y62">Patrol Y62</option>
          <option value="Patrol Y63">Patrol Y63</option>
          <option value="Бусад">Бусад</option>
        </select>
      </div>

      <div class="form-group">
        <label>Улсын дугаар</label>
        <input id="repairPlate" placeholder="Жишээ: 1234 УБА">
      </div>

      <div class="form-group">
        <label>Засварын төрөл *</label>
        <select id="repairType" required>
          <option value="Хөдөлгүүрийн засвар">Хөдөлгүүрийн засвар</option>
          <option value="Явах эд ангийн засвар">Явах эд ангийн засвар</option>
          <option value="Кузов засвар">Кузов засвар</option>
          <option value="Цахилгааны засвар">Цахилгааны засвар</option>
          <option value="Тос тосолгоо">Тос тосолгоо</option>
          <option value="Сэлбэг солих">Сэлбэг солих</option>
          <option value="Бусад">Бусад</option>
        </select>
      </div>

      <div class="form-group">
        <label>Ямар эд анги дээр ажилласан бэ? *</label>
        <input id="repairComponent" required
          placeholder="Жишээ: Урд тэнхлэг, хөдөлгүүр, крыло">
      </div>

      <div class="form-group">
        <label>Ямар засвар хийсэн бэ? *</label>
        <textarea id="repairDescription" required
          placeholder="Жишээ: Урд ступицийн холхивч сольсон, амортизатор засварласан..."></textarea>
      </div>

      <div class="form-group">
        <label>Ашигласан / сольсон сэлбэг</label>
        <textarea id="repairParts"
          placeholder="Жишээ: Урд ступиц - 2 ширхэг&#10;Холхивч - 2 ширхэг&#10;Боолт - 4 ширхэг"></textarea>
      </div>

      <div class="form-group">
        <label>Засварласан сэлбэгийн тоо</label>
        <input type="number" id="repairPartQty" min="0" step="1" value="0">
      </div>

      <div class="form-group">
        <label>Сэлбэгийн зардал (₮)</label>
        <input type="number" id="repairPartsCost" min="0" value="0">
      </div>

      <div class="form-group">
        <label>Ажлын хөлс (₮)</label>
        <input type="number" id="repairLaborCost" min="0" value="0">
      </div>

      <div class="form-group">
        <label>Засвар хийсэн механик / ажилтан</label>
        <input id="repairMechanic" placeholder="Нэр">
      </div>

      <div class="form-group">
        <label>Нэмэлт тайлбар</label>
        <textarea id="repairNote" placeholder="Нэмэлт мэдээлэл..."></textarea>
      </div>

      <div class="form-actions">
        <button type="button" class="secondary" onclick="closeRepairModal()">Болих</button>
        <button type="submit" class="primary" id="repairSubmitBtn">Хадгалах</button>
      </div>

    </form>
  </div>
</div>

<script>
const STORAGE_KEY = "patrol_inventory_v2";
const REPAIR_STORAGE_KEY = "patrol_repair_history_v1";

const initialParts = [
  {id:1,name:"Урд ступиц",eng:"Front Wheel Hub",oem:"40202-VC000",cat:"Явах эд анги",model:"Y61",qty:5,price:180000,icon:"⚙️"},
  {id:2,name:"Урд крыло",eng:"Front Fender",oem:"63100-VC000",cat:"Кузов",model:"Y61",qty:3,price:450000,icon:"🚘"},
  {id:3,name:"Агаар шүүгч",eng:"Air Filter",oem:"16546-VC10A",cat:"Хөдөлгүүр",model:"Y61",qty:10,price:45000,icon:"🔧"},
  {id:4,name:"Тосны шүүр",eng:"Oil Filter",oem:"15208-65F0E",cat:"Хөдөлгүүр",model:"Y61",qty:8,price:35000,icon:"🔩"},
  {id:5,name:"Амортизатор",eng:"Shock Absorber",oem:"E6210-VC000",cat:"Явах эд анги",model:"Y61",qty:4,price:280000,icon:"⚙️"},
  {id:6,name:"Урд гэрэл",eng:"Headlight",oem:"26010-VC000",cat:"Цахилгаан",model:"Y61",qty:2,price:650000,icon:"💡"},
  {id:7,name:"Радиатор",eng:"Radiator",oem:"21410-VC000",cat:"Хөдөлгүүр",model:"Y61",qty:2,price:520000,icon:"🔧"},
  {id:8,name:"Арын бампер",eng:"Rear Bumper",oem:"85022-VC000",cat:"Кузов",model:"Y61",qty:1,price:700000,icon:"🚘"},
  {id:9,name:"Салон шүүлтүүр",eng:"Cabin Filter",oem:"27277-VC000",cat:"Салон",model:"Y61",qty:6,price:40000,icon:"🧰"},
  {id:10,name:"Хойд гэрэл",eng:"Rear Tail Light",oem:"26550-VC000",cat:"Цахилгаан",model:"Y60",qty:3,price:300000,icon:"💡"},
  {id:11,name:"Хөдөлгүүрийн ремень",eng:"Drive Belt",oem:"11720-VC000",cat:"Хөдөлгүүр",model:"Y60",qty:4,price:85000,icon:"🔩"},
  {id:12,name:"Урд амортизатор",eng:"Front Shock",oem:"E6210-1LB0A",cat:"Явах эд анги",model:"Y62",qty:2,price:550000,icon:"⚙️"},
  {id:13,name:"Толь",eng:"Side Mirror",oem:"96302-1LB0A",cat:"Кузов",model:"Y62",qty:2,price:420000,icon:"🚘"},
  {id:14,name:"Стартер",eng:"Starter Motor",oem:"23300-1LB0A",cat:"Цахилгаан",model:"Y62",qty:1,price:650000,icon:"🔋"},
  {id:15,name:"Генератор",eng:"Alternator",oem:"23100-1LB0A",cat:"Цахилгаан",model:"Y62",qty:1,price:780000,icon:"⚡"},
  {id:16,name:"Арын хаалганы бариул",eng:"Tailgate Handle",oem:"90606-1LB0A",cat:"Кузов",model:"Y62",qty:3,price:120000,icon:"🚘"}
];

let parts = loadParts();
let repairs = loadRepairs();
let selectedModel = "all";

function filterModel(model){
  selectedModel=model;
  document.querySelectorAll(".model-btn").forEach(button=>{
    button.classList.toggle("active",button.dataset.model===model);
  });
  render();
}

function loadParts(){
  try{
    const saved=localStorage.getItem(STORAGE_KEY);
    const data=saved?JSON.parse(saved):initialParts;
    if(!Array.isArray(data))return initialParts.map(p=>({...p}));
    return data.map(p=>({
      ...p,
      qty:Math.max(0,Number(p.qty)||0),
      price:Math.max(0,Number(p.price)||0)
    }));
  }catch(error){
    return initialParts.map(p=>({...p}));
  }
}

function save(){
  localStorage.setItem(STORAGE_KEY,JSON.stringify(parts));
  render();
}

/* ЗАСВАРЫН МЭДЭЭЛЭЛ ХАДГАЛАХ */
function loadRepairs(){
  try{
    const saved=localStorage.getItem(REPAIR_STORAGE_KEY);
    const data=saved?JSON.parse(saved):[];
    return Array.isArray(data)?data:[];
  }catch(error){
    return [];
  }
}

function saveRepairs(){
  localStorage.setItem(REPAIR_STORAGE_KEY,JSON.stringify(repairs));
  renderRepairs();
}

function money(value){
  return Number(value||0).toLocaleString("mn-MN")+" ₮";
}

function updateStats(){
  document.getElementById("totalTypes").textContent=parts.length;

  document.getElementById("totalStock").textContent=
    parts.reduce((sum,p)=>sum+p.qty,0);

  document.getElementById("outStock").textContent=
    parts.filter(p=>p.qty===0).length;

  const totalValue=parts.reduce(
    (sum,p)=>sum+(Number(p.price)||0)*p.qty,0
  );

  document.getElementById("totalValue").textContent=money(totalValue);
}

function render(){
  const grid=document.getElementById("partsGrid");
  const search=document.getElementById("search").value.toLowerCase().trim();
  const model=selectedModel;
  const category=document.getElementById("categoryFilter").value;

  const filtered=parts.filter(p=>{
    const text=[p.name,p.eng,p.oem,p.model,p.cat].join(" ").toLowerCase();

    return text.includes(search) &&
      (model==="all" || p.model===model) &&
      (category==="all" || p.cat===category);
  });

  document.getElementById("resultCount").textContent=
    filtered.length+" сэлбэг";

  if(filtered.length===0){
    grid.innerHTML='<div class="empty">Сэлбэг олдсонгүй.</div>';
    updateStats();
    return;
  }

  grid.innerHTML=filtered.map(p=>`
    <article class="card">
      <div class="part-image">
        ${p.image
          ? `<img src="${escapeHTML(p.image)}" alt="${escapeHTML(p.name)}" onerror="this.style.display='none';this.parentElement.textContent='${escapeHTML(p.icon||"🔧")}';">`
          : escapeHTML(p.icon||"🔧")}
      </div>

      <div class="card-body">
        <h3>${escapeHTML(p.name)}</h3>
        <div class="english">${escapeHTML(p.eng||"")}</div>
        <div class="oem">OEM: ${escapeHTML(p.oem||"Оруулаагүй")}</div>

        <div class="tags">
          <span class="tag">${escapeHTML(p.model)}</span>
          <span class="tag">${escapeHTML(p.cat)}</span>
        </div>

        <div class="part-price">
          ${money(p.price)}
          <small>Нэг ширхэгийн үнэ</small>
        </div>

        <div class="part-total">
          Нийт үнэ: ${money(p.price*p.qty)}
        </div>

        <div class="stock">
          Үлдэгдэл:
          <strong>${p.qty} ширхэг</strong>
          ${p.qty===0?" — Дууссан":""}
        </div>

        <div class="card-actions">
          <div class="qty-control">
            <button class="secondary" onclick="changeQty(${p.id},-1)">−</button>
            <strong>${p.qty}</strong>
            <button class="secondary" onclick="changeQty(${p.id},1)">+</button>
          </div>

          <button class="secondary" onclick="openEdit(${p.id})">Засах</button>
          <button class="danger" onclick="deletePart(${p.id})">Устгах</button>
        </div>
      </div>
    </article>
  `).join("");

  updateStats();
}

function escapeHTML(value){
  return String(value??"").replace(/[&<>"']/g,char=>({
    "&":"&amp;",
    "<":"&lt;",
    ">":"&gt;",
    '"':"&quot;",
    "'":"&#39;"
  })[char]);
}

function changeQty(id,amount){
  const p=parts.find(x=>x.id===id);
  if(!p)return;
  p.qty=Math.max(0,p.qty+amount);
  save();
}

function openAdd(){
  document.getElementById("partForm").reset();
  document.getElementById("editId").value="";
  document.getElementById("qty").value=1;
  document.getElementById("price").value=0;
  document.getElementById("modalTitle").textContent="Шинэ сэлбэг нэмэх";
  document.getElementById("submitBtn").textContent="Хадгалах";
  document.getElementById("partModal").style.display="flex";
}

function openEdit(id){
  const p=parts.find(x=>x.id===id);
  if(!p)return;

  document.getElementById("editId").value=p.id;
  document.getElementById("name").value=p.name||"";
  document.getElementById("eng").value=p.eng||"";
  document.getElementById("oem").value=p.oem||"";
  document.getElementById("model").value=p.model||"Y61";
  document.getElementById("cat").value=p.cat||"Бусад";
  document.getElementById("qty").value=p.qty;
  document.getElementById("price").value=p.price||0;
  document.getElementById("image").value=p.image||"";

  document.getElementById("modalTitle").textContent="Сэлбэг засах";
  document.getElementById("submitBtn").textContent="Өөрчлөлт хадгалах";
  document.getElementById("partModal").style.display="flex";
}

function closeModal(){
  document.getElementById("partModal").style.display="none";
}

document.getElementById("partForm").addEventListener("submit",function(e){
  e.preventDefault();

  const editId=document.getElementById("editId").value;

  const partData={
    name:document.getElementById("name").value.trim(),
    eng:document.getElementById("eng").value.trim(),
    oem:document.getElementById("oem").value.trim(),
    model:document.getElementById("model").value,
    cat:document.getElementById("cat").value,
    qty:Math.max(0,Math.floor(Number(document.getElementById("qty").value)||0)),
    price:Math.max(0,Math.floor(Number(document.getElementById("price").value)||0)),
    image:document.getElementById("image").value.trim(),
    icon:"🔧"
  };

  if(!partData.name){
    alert("Сэлбэгийн нэрээ оруулна уу.");
    return;
  }

  if(editId){
    const index=parts.findIndex(p=>p.id===Number(editId));
    if(index!==-1){
      parts[index]={...parts[index],...partData};
    }
  }else{
    partData.id=Date.now();
    parts.push(partData);
  }

  save();
  closeModal();
});

function deletePart(id){
  const p=parts.find(x=>x.id===id);
  if(!p)return;

  if(confirm(`"${p.name}" сэлбэгийг устгах уу?`)){
    parts=parts.filter(x=>x.id!==id);
    save();
  }
}

/* =================================
   ЗАСВАРЫН БҮРТГЭЛИЙН СИСТЕМ
================================= */

function openRepairAdd(){
  document.getElementById("repairForm").reset();

  document.getElementById("repairEditId").value="";
  document.getElementById("repairDate").value=
    new Date().toLocaleDateString("en-CA");

  document.getElementById("repairPartQty").value=0;
  document.getElementById("repairPartsCost").value=0;
  document.getElementById("repairLaborCost").value=0;

  document.getElementById("repairModalTitle").textContent=
    "Шинэ засвар бүртгэх";

  document.getElementById("repairSubmitBtn").textContent="Хадгалах";
  document.getElementById("repairModal").style.display="flex";
}

function closeRepairModal(){
  document.getElementById("repairModal").style.display="none";
}

function openRepairEdit(id){
  const r=repairs.find(x=>x.id===id);
  if(!r)return;

  document.getElementById("repairEditId").value=r.id;
  document.getElementById("repairDate").value=r.date||"";
  document.getElementById("repairBrand").value=r.brand||"";
  document.getElementById("repairModel").value=r.model||"Бусад";
  document.getElementById("repairPlate").value=r.plate||"";
  document.getElementById("repairType").value=r.type||"Бусад";
  document.getElementById("repairComponent").value=r.component||"";
  document.getElementById("repairDescription").value=r.description||"";
  document.getElementById("repairParts").value=r.parts||"";
  document.getElementById("repairPartQty").value=r.partQty||0;
  document.getElementById("repairPartsCost").value=r.partsCost||0;
  document.getElementById("repairLaborCost").value=r.laborCost||0;
  document.getElementById("repairMechanic").value=r.mechanic||"";
  document.getElementById("repairNote").value=r.note||"";

  document.getElementById("repairModalTitle").textContent=
    "Засварын мэдээлэл засах";

  document.getElementById("repairSubmitBtn").textContent=
    "Өөрчлөлт хадгалах";

  document.getElementById("repairModal").style.display="flex";
}

/* ЗАСВАРЫН МЭДЭЭЛЭЛ ХАДГАЛАХ */
document.getElementById("repairForm").addEventListener("submit",function(e){
  e.preventDefault();

  const editId=document.getElementById("repairEditId").value;

  const repairData={
    date:document.getElementById("repairDate").value,
    brand:document.getElementById("repairBrand").value.trim(),
    model:document.getElementById("repairModel").value,
    plate:document.getElementById("repairPlate").value.trim(),
    type:document.getElementById("repairType").value,
    component:document.getElementById("repairComponent").value.trim(),
    description:document.getElementById("repairDescription").value.trim(),
    parts:document.getElementById("repairParts").value.trim(),
    partQty:Math.max(0,Number(document.getElementById("repairPartQty").value)||0),
    partsCost:Math.max(0,Number(document.getElementById("repairPartsCost").value)||0),
    laborCost:Math.max(0,Number(document.getElementById("repairLaborCost").value)||0),
    mechanic:document.getElementById("repairMechanic").value.trim(),
    note:document.getElementById("repairNote").value.trim()
  };

  if(!repairData.date||!repairData.brand||!repairData.component||!repairData.description){
    alert("Заавал бөглөх мэдээллээ оруулна уу.");
    return;
  }

  if(editId){
    const index=repairs.findIndex(r=>r.id===Number(editId));

    if(index!==-1){
      repairs[index]={...repairs[index],...repairData};
    }
  }else{
    repairData.id=Date.now();
    repairs.push(repairData);
  }

  saveRepairs();
  closeRepairModal();

  alert("Засварын мэдээлэл амжилттай хадгалагдлаа.");
});

/* ОГНООГ ХАРАГДАХ БАЙДЛААР ХЭВЛЭХ */
function formatDate(date){
  if(!date)return "Огноогүй";

  const parts=date.split("-");
  if(parts.length!==3)return date;

  return parts[0]+" оны "+Number(parts[1])+" сарын "+Number(parts[2])+" өдөр";
}

/* ЗАСВАРЫН ЖАГСААЛТ */
function renderRepairs(){

  const list=document.getElementById("repairList");
  const search=document.getElementById("repairSearch").value.toLowerCase().trim();
  const year=document.getElementById("repairYear").value;
  const type=document.getElementById("repairTypeFilter").value;

  const filtered=repairs.filter(r=>{
    const text=[
      r.brand,r.model,r.plate,r.type,
      r.component,r.description,r.parts,r.mechanic
    ].join(" ").toLowerCase();

    return text.includes(search) &&
      (year==="all" || r.date?.startsWith(year)) &&
      (type==="all" || r.type===type);
  });

  /* СТАТИСТИК */
  document.getElementById("repairTotal").textContent=repairs.length;

  const uniqueCars=new Set(
    repairs.map(r=>(r.plate||r.brand+" "+r.model).toLowerCase())
  );

  document.getElementById("repairCars").textContent=uniqueCars.size;

  const totalRepairCost=repairs.reduce(
    (sum,r)=>sum+(Number(r.partsCost)||0)+(Number(r.laborCost)||0),0
  );

  document.getElementById("repairMoney").textContent=money(totalRepairCost);

  document.getElementById("repairCount").textContent=
    filtered.length+" бүртгэл";

  /* БҮРТГЭЛТЭЙ ОНУУДЫГ ШҮҮЛТҮҮРТ ОРУУЛАХ */
  const yearSelect=document.getElementById("repairYear");
  const currentYear=yearSelect.value;

  const years=[...new Set(
    repairs.map(r=>r.date?r.date.substring(0,4):null).filter(Boolean)
  )].sort((a,b)=>b-a);

  yearSelect.innerHTML='<option value="all">Бүх он</option>';

  years.forEach(y=>{
    const option=document.createElement("option");
    option.value=y;
    option.textContent=y+" он";
    yearSelect.appendChild(option);
  });

  yearSelect.value=years.includes(currentYear)?currentYear:"all";

  if(filtered.length===0){
    list.innerHTML=`
      <div class="repair-empty">
        <div style="font-size:35px">🔧</div>
        <strong>Засварын бүртгэл олдсонгүй.</strong>
        <p>Шинэ засвар бүртгэх товч дээр дарж мэдээллээ оруулна уу.</p>
      </div>
    `;
    return;
  }

  /* СҮҮЛД БҮРТГЭСЭН ЗАСВАРЫГ ЭХЭНД ХАРУУЛАХ */
  filtered.sort((a,b)=>b.date.localeCompare(a.date));

  list.innerHTML=filtered.map(r=>`
    <article class="repair-card">

      <div class="repair-card-top">
        <div>
          <h3>${escapeHTML(r.brand)} ${escapeHTML(r.model)}</h3>
          <span style="font-size:12px;color:#cbd5e1">
            ${escapeHTML(r.plate||"Улсын дугаар оруулаагүй")}
          </span>
        </div>

        <span class="repair-date">
          ${escapeHTML(r.date)}
        </span>
      </div>

      <div class="repair-card-body">

        <div class="repair-info">
          <div>
            <small>Засварын огноо</small>
            <strong>${escapeHTML(formatDate(r.date))}</strong>
          </div>

          <div>
            <small>Засварын төрөл</small>
            <strong>${escapeHTML(r.type)}</strong>
          </div>

          <div>
            <small>Засварласан эд анги</small>
            <strong>${escapeHTML(r.component)}</strong>
          </div>

          <div>
            <small>Ажилтан / механик</small>
            <strong>${escapeHTML(r.mechanic||"Оруулаагүй")}</strong>
          </div>
        </div>

        <div class="repair-detail">
          <strong>🔧 Хийсэн засвар:</strong><br>
          ${escapeHTML(r.description)}
        </div>

        <div class="repair-detail">
          <strong>⚙️ Ашигласан / сольсон сэлбэг:</strong><br>
          ${r.parts
            ? escapeHTML(r.parts).replace(/\n/g,"<br>")
            : "Сэлбэгийн мэдээлэл оруулаагүй"}
          <br><br>
          <strong>Тоо ширхэг:</strong>
          ${Number(r.partQty)||0} ширхэг
        </div>

        ${r.note?`
          <div class="repair-detail">
            <strong>📝 Нэмэлт тайлбар:</strong><br>
            ${escapeHTML(r.note)}
          </div>
        `:""}

        <div class="repair-cost">
          Нийт төлбөр:
          ${money((Number(r.partsCost)||0)+(Number(r.laborCost)||0))}
        </div>

        <div class="repair-info">
          <div>
            <small>Сэлбэгийн зардал</small>
            <strong>${money(r.partsCost)}</strong>
          </div>
          <div>
            <small>Ажлын хөлс</small>
            <strong>${money(r.laborCost)}</strong>
          </div>
        </div>

        <div class="repair-actions">
          <button class="secondary" onclick="openRepairEdit(${r.id})">
            ✏️ Засах
          </button>

          <button class="danger" onclick="deleteRepair(${r.id})">
            🗑 Устгах
          </button>
        </div>

      </div>
    </article>
  `).join("");
}

/* ЗАСВАР УСТГАХ */
function deleteRepair(id){
  const repair=repairs.find(r=>r.id===id);
  if(!repair)return;

  if(confirm(
    repair.brand+" "+repair.model+
    " машины засварын бүртгэлийг устгах уу?"
  )){
    repairs=repairs.filter(r=>r.id!==id);
    saveRepairs();
  }
}

/* ХАЙЛТ, ШҮҮЛТҮҮР */
document.getElementById("repairSearch").addEventListener("input",renderRepairs);

document.getElementById("repairYear").addEventListener("change",renderRepairs);

document.getElementById("repairTypeFilter").addEventListener("change",renderRepairs);

document.getElementById("search").addEventListener("input",render);

document.getElementById("categoryFilter").addEventListener("change",render);

document.getElementById("partModal").addEventListener("click",function(e){
  if(e.target===this)closeModal();
});

document.getElementById("repairModal").addEventListener("click",function(e){
  if(e.target===this)closeRepairModal();
});

/* АНХ АЧААЛАХ */
render();
renderRepairs();

</script>

</body>
</html>
