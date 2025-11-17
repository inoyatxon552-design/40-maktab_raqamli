<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kitobxon Formulyari</title>
<style>
body {margin:0;font-family:Arial,sans-serif;background:url('https://images.unsplash.com/photo-1512820790803-83ca734da794') no-repeat center/cover;background-size:cover;color:#fff;}
.overlay {background:rgba(0,0,0,0.65);width:100%;height:100vh;display:flex;flex-direction:column;justify-content:center;align-items:center;padding:20px;box-sizing:border-box;}
h1{font-size:4vw;margin-bottom:50px;text-transform:uppercase;text-align:center;}
button{padding:10px 20px;margin:5px;font-size:1rem;border:none;border-radius:6px;cursor:pointer;background:#ffb74d;color:#000;font-weight:bold;transition:0.3s;}
button:hover{background:#ffa726;}
.panel{display:none;background:rgba(255,255,255,0.95);color:#000;padding:20px;border-radius:12px;max-width:800px;margin:auto;text-align:center;box-shadow:0 0 15px rgba(0,0,0,0.5);}
.card{background:#f0f0f0;padding:10px;border-radius:8px;margin:10px 0;text-align:left;box-shadow:0 0 8px rgba(0,0,0,0.2);}
.tabBtn{background:#4fc3f7;color:#fff;}
.tabBtn.active{background:#0288d1;}
.backHome{margin-top:10px;background:#4fc3f7;color:#fff;}
.tabContent{display:none;margin-top:20px;text-align:left;}
input,select{width:90%;padding:10px;margin:5px 0;border-radius:6px;border:1px solid #aaa;font-size:1rem;box-sizing:border-box;}
#bookCover img{width:100px;height:150px;border:1px solid #ccc;border-radius:6px;}
@media(max-width:600px){h1{font-size:7vw;}button{width:80%;font-size:1rem;}.panel{width:90%;padding:15px;}input,select{width:85%;} #bookCover img{width:70px;height:100px;}}
</style>
</head>
<body>

<div class="overlay" id="homeScreen">
  <h1>KITOBXON FORMULYARI</h1>
  <button id="studentBtn">O'quvchi</button>
  <button id="adminBtn">Admin</button>
</div>

<!-- Student Panel -->
<div class="panel" id="studentPanel">
  <h2>O'quvchi Login</h2>
  <input id="studentLogin" placeholder="Login"><br>
  <input id="studentPass" type="password" placeholder="Parol"><br>
  <button id="studentLoginBtn">Kirish</button>
  <button class="backHome" onclick="backHome()">⬅ Bosh sahifa</button>

  <div id="studentContent" style="display:none;">
    <div>
      <button class="tabBtn active" onclick="openStudentTab('myOrdersTab')">Mening buyurtmalarim</button>
      <button class="tabBtn" onclick="openStudentTab('newOrderTab')">Yangi buyurtma</button>
    </div>
    <div id="myOrdersTab" class="tabContent"></div>

    <!-- New Order Tab with Categories -->
    <div id="newOrderTab" class="tabContent">
      <label for="categorySelect"><b>Kitob turini tanlang:</b></label><br>
      <select id="categorySelect" onchange="showBooksByCategory()">
        <option value="" selected disabled>Turini tanlang</option>
        <option value="badiiy">Badiiy adabiyotlar</option>
        <option value="jahon">Jahon adabiyoti</option>
        <option value="siyosiy">Siyosiy adabiyotlar</option>
      </select><br><br>

      <div id="bookContainer"></div>
      <div id="bookCover" style="margin-top:10px;">
        <img id="coverImg" src="" alt="" style="display:none;width:100px;height:150px;border:1px solid #ccc;border-radius:6px;">
      </div>
      <button id="studentOrderBtn">Buyurtma berish</button>
    </div>
  </div>
</div>

<!-- Admin Panel -->
<div class="panel" id="adminPanel">
  <h2>Admin Login</h2>
  <input id="adminLogin" placeholder="Login"><br>
  <input id="adminPass" type="password" placeholder="Parol"><br>
  <button id="adminLoginBtn">Kirish</button>
  <button class="backHome" onclick="backHome()">⬅ Bosh sahifa</button>

  <div id="adminContent" style="display:none;">
    <div>
      <button class="tabBtn active" onclick="openAdminTab('pendingTab')">Kelgan buyurtmalar</button>
      <button class="tabBtn" onclick="openAdminTab('approvedTab')">Tasdiqlangan buyurtmalar</button>
    </div>
    <div id="pendingTab" class="tabContent"></div>
    <div id="approvedTab" class="tabContent"></div>
  </div>
</div>

<script>
// --- Users & Orders ---
const studentUsers = [ {login:'ali', pass:'123'}, {login:'mina', pass:'456'} ];
const adminUsers = [ {login:'admin', pass:'admin'} ];
let orders = JSON.parse(localStorage.getItem('orders')||'[]');

// --- Books by Category ---
const books = {
  badiiy: [
    {name:"Suv ostida 80 ming kilometr", cover:"https://via.placeholder.com/100x150?text=Suv+ostida"},
    {name:"Oq devorlar", cover:"https://via.placeholder.com/100x150?text=Oq+devorlar"}
  ],
  jahon: [
    {name:"Yulduzlar orasida", cover:"https://via.placeholder.com/100x150?text=Yulduzlar+orasida"},
    {name:"Sirli bog'", cover:"https://via.placeholder.com/100x150?text=Sirli+bog"}
  ],
  siyosiy: [
    {name:"Demokratiya", cover:"https://via.placeholder.com/100x150?text=Demokratiya"},
    {name:"Konstitutsiya asoslari", cover:"https://via.placeholder.com/100x150?text=Konstitutsiya+asoslari"}
  ]
};

// --- Panel Switch ---
document.getElementById('studentBtn').addEventListener('click', ()=>{
  document.getElementById('homeScreen').style.display='none';
  document.getElementById('studentPanel').style.display='block';
});
document.getElementById('adminBtn').addEventListener('click', ()=>{
  document.getElementById('homeScreen').style.display='none';
  document.getElementById('adminPanel').style.display='block';
});

function backHome(){
  document.getElementById('studentPanel').style.display='none';
  document.getElementById('adminPanel').style.display='none';
  document.getElementById('studentContent').style.display='none';
  document.getElementById('adminContent').style.display='none';
  document.getElementById('homeScreen').style.display='flex';
}

// --- Student Login ---
document.getElementById('studentLoginBtn').addEventListener('click', ()=>{
  const l = document.getElementById('studentLogin').value;
  const p = document.getElementById('studentPass').value;
  const user = studentUsers.find(u=>u.login===l && u.pass===p);
  if(user){
    alert('Tizimga kirdingiz!');
    document.getElementById('studentLogin').style.display='none';
    document.getElementById('studentPass').style.display='none';
    document.getElementById('studentLoginBtn').style.display='none';
    document.getElementById('studentContent').style.display='block';
    openStudentTab('myOrdersTab');
    showStudentOrders(l);
  } else alert('Login yoki parol xato');
});

function openStudentTab(tabId){
  const tabs = document.querySelectorAll('#studentContent .tabContent');
  tabs.forEach(t=>t.style.display='none');
  document.getElementById(tabId).style.display='block';
  const btns = document.querySelectorAll('#studentContent .tabBtn');
  btns.forEach(b=>b.classList.remove('active'));
  event.currentTarget.classList.add('active');
}

// --- Show student orders with "Tasdiqlandi va berildi" ---
function showStudentOrders(login){
  const div = document.getElementById('myOrdersTab');
  div.innerHTML='';
  orders.filter(o=>o.user===login).forEach(o=>{
    let statusText = (o.status==='approved') ? 'Tasdiqlandi va berildi' : o.status;
    let text = `<div class='card'><b>Kitob:</b> ${o.book}<br><b>Status:</b> ${statusText}`;
    if(o.status==='approved'){ 
      text+=`<br><b>Berilgan:</b> ${o.give}<br><b>Qaytarish:</b> ${o.ret}`;
    }
    text+='</div>';
    div.innerHTML+=text;
  });
}

// --- Show books by category ---
function showBooksByCategory(){
  const category = document.getElementById('categorySelect').value;
  const container = document.getElementById('bookContainer');
  container.innerHTML = '';
  if(!category) return;
  books[category].forEach(b=>{
    const btn = document.createElement('button');
    btn.textContent = b.name;
    btn.style.display='block';
    btn.style.margin='5px 0';
    btn.onclick = ()=>{
      document.getElementById('coverImg').src = b.cover;
      document.getElementById('coverImg').style.display='block';
      document.getElementById('studentOrderBtn').onclick = ()=>{
        const login = document.getElementById('studentLogin').value;
        orders.push({user:login, book:b.name, status:'pending', give:'', ret:'', returned:false});
        localStorage.setItem('orders', JSON.stringify(orders));
        alert('Buyurtma yuborildi, admin tasdiqlashini kuting');
        showStudentOrders(login);
      };
    };
    container.appendChild(btn);
  });
}

// --- Admin Login ---
document.getElementById('adminLoginBtn').addEventListener('click', ()=>{
  const l = document.getElementById('adminLogin').value;
  const p = document.getElementById('adminPass').value;
  const user = adminUsers.find(u=>u.login===l && u.pass===p);
  if(user){
    alert('Admin tizimga kirdi!');
    document.getElementById('adminLogin').style.display='none';
    document.getElementById('adminPass').style.display='none';
    document.getElementById('adminLoginBtn').style.display='none';
    document.getElementById('adminContent').style.display='block';
    showAdminOrders();
    openAdminTab('pendingTab');
  } else alert('Login yoki parol xato');
});

function openAdminTab(tabId){
  const tabs = document.querySelectorAll('#adminContent .tabContent');
  tabs.forEach(t=>t.style.display='none');
  document.getElementById(tabId).style.display='block';
  const btns = document.querySelectorAll('#adminContent .tabBtn');
  btns.forEach(b=>b.classList.remove('active'));
  event.currentTarget.classList.add('active');
}

function showAdminOrders(){
  const pendingDiv = document.getElementById('pendingTab');
  const approvedDiv = document.getElementById('approvedTab');
  pendingDiv.innerHTML=''; approvedDiv.innerHTML='';

  orders.forEach((o,i)=>{
    if(o.status==='pending'){
      pendingDiv.innerHTML+=`<div class='card'><b>O'quvchi:</b> ${o.user}<br><b>Kitob:</b> ${o.book}<br><button onclick="approveOrder(${i})">Tasdiqlash</button></div>`;
    } else if(o.status==='approved'){
      approvedDiv.innerHTML+=`<div class='card'><b>O'quvchi:</b> ${o.user}<br><b>Kitob:</b> ${o.book}<br><b>Berilgan:</b> ${o.give}<br><b>Qaytarish:</b> ${o.ret}</div>`;
    }
  });
}

// --- Approve Order ---
window.approveOrder = function(i){
  const give = prompt('Berilgan sanani kiriting (YYYY-MM-DD):');
  const ret = prompt('Qaytarish sanasini kiriting (YYYY-MM-DD):');
  if(!give || !ret){ alert('Sanalarni kiriting'); return; }
  orders[i].status='approved';
  orders[i].give=give;
  orders[i].ret=ret;
  orders[i].returned=false;
  localStorage.setItem('orders', JSON.stringify(orders));
  showAdminOrders();
  alert('Buyurtma tasdiqlandi');
};
</script>

</body>
</html>

