<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>سنا البصر</title>

<style>
body{
  margin:0;
  font-family: system-ui, Arial;
  background:#eef2f5;
}

.page{
  display:none;
  padding:20px;
  min-height:100vh;
  overflow-y:auto;
  -webkit-overflow-scrolling:touch;
  padding-bottom:90px;
}

.active{display:block;}

.card{
  background:white;
  padding:15px;
  margin:10px 0;
  border-radius:15px;
  box-shadow:0 4px 10px rgba(0,0,0,0.1);
}

button{
  width:100%;
  padding:12px;
  margin-top:10px;
  border:none;
  border-radius:20px;
  background:#0b3c5d;
  color:white;
  font-size:16px;
}

input,select{
  width:100%;
  padding:10px;
  margin-top:8px;
  border-radius:10px;
  border:1px solid #ccc;
  font-size:16px;
}

nav{
  position:fixed;
  bottom:0;
  width:100%;
  display:flex;
  justify-content:space-around;
  background:white;
  padding:10px;
  padding-bottom:calc(10px + env(safe-area-inset-bottom));
}

nav button{
  width:30%;
  background:#0b3c5d;
  font-size:14px;
  border-radius:12px;
}
</style>
</head>

<body>

<!-- SPLASH -->
<div id="splash" class="page active">
  <div class="card">
    <h2>مرحبا بكم في عيادة سنا البصر</h2>
    <p>نحافظ على صحة عينيك بأحدث التقنيات</p>
    <button onclick="go('login')">التالي</button>
  </div>
</div>

<!-- LOGIN -->
<div id="login" class="page">
  <div class="card">
    <h3>تسجيل الدخول</h3>
    <input id="name" placeholder="الاسم">
    <button onclick="go('home')">دخول</button>
  </div>
</div>

<!-- HOME -->
<div id="home" class="page">
  <div class="card">
    <h3 id="welcome"></h3>

    <button onclick="go('booking')">احجز موعد</button>
    <button onclick="go('vision')">فحص النظر</button>
    <button onclick="go('doctors')">الأطباء</button>
    <button onclick="go('contact')">تواصل معنا</button>
    <button onclick="go('appointments')">مواعيدي</button>
  </div>
</div>

<!-- BOOKING -->
<div id="booking" class="page">
  <div class="card">
    <h3>حجز موعد</h3>

    <select>
      <option>فحص نظر</option>
      <option>فحص شبكية</option>
      <option>نظارات طبية</option>
    </select>

    <select>
      <option>جازان</option>
      <option>الرياض</option>
      <option>جدة</option>
    </select>

    <input type="date">
    <input type="time">
    <input placeholder="رقم الجوال">

    <button onclick="book()">تأكيد الحجز</button>
    <p id="msg"></p>
  </div>
</div>

<!-- DOCTORS -->
<div id="doctors" class="page">
  <div class="card">
    <h3>الأطباء والسير الذاتية</h3>

    <div class="card">
      <h4>د. أحمد العتيبي</h4>
      <p>تخصص: طب وجراحة العيون</p>
      <p>خبرة: 10 سنوات</p>
      <p>السيرة: متخصص في عمليات تصحيح النظر وزراعة العدسات.</p>
    </div>

    <div class="card">
      <h4>د. سارة القحطاني</h4>
      <p>تخصص: الشبكية</p>
      <p>خبرة: 8 سنوات</p>
      <p>السيرة: خبيرة في أمراض الشبكية والسكري.</p>
    </div>

    <div class="card">
      <h4>د. محمد الشهري</h4>
      <p>تخصص: قياس النظر</p>
      <p>خبرة: 6 سنوات</p>
      <p>السيرة: متخصص في الفحوصات البصرية والنظارات الطبية.</p>
    </div>

  </div>
</div>

<!-- APPOINTMENTS -->
<div id="appointments" class="page">
  <div class="card">
    <h3>مواعيدي</h3>
    <div id="list"></div>
  </div>
</div>

<!-- VISION -->
<div id="vision" class="page">
  <div class="card">
    <h3>اختبار النظر</h3>

    <div style="text-align:center;font-size:70px">E</div>
    <div style="text-align:center;font-size:50px">F P</div>
    <div style="text-align:center;font-size:35px">T O Z</div>
    <div style="text-align:center;font-size:25px">L P E D</div>
    <div style="text-align:center;font-size:18px">F E L O P Z D</div>

    <button onclick="result()">عرض النتيجة</button>
    <p id="res"></p>

    <p id="doctorMsg" style="color:#b00020;font-weight:bold;"></p>
  </div>
</div>

<!-- CONTACT -->
<div id="contact" class="page">
  <div class="card">
    <h3>تواصل معنا</h3>
    <p>📞 000000000</p>
    <p>📍 السعودية</p>
    <button>واتساب</button>
  </div>
</div>

<nav>
  <button onclick="go('home')">الرئيسية</button>
  <button onclick="go('booking')">الحجز</button>
  <button onclick="go('vision')">فحص النظر</button>
</nav>

<script>

let bookings = [];

function go(page){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById(page).classList.add('active');

  if(page=='home'){
    document.getElementById('welcome').innerText =
    "مرحباً " + (document.getElementById('name').value || "بك");
  }

  if(page=='appointments'){
    show();
  }
}

function book(){
  let id = Math.floor(Math.random()*10000);

  bookings.push({
    id:id,
    date:new Date().toLocaleString()
  });

  document.getElementById("msg").innerText = "تم الحجز بنجاح";

  setTimeout(()=> go('home'), 1000);
}

function show(){
  let html = "";

  bookings.forEach((b,i)=>{
    html += `
    <div class="card">
      رقم الحجز: ${b.id}<br>
      ${b.date}

      <button onclick="edit(${i})">تعديل</button>
      <button onclick="del(${i})" style="background:#c62828">حذف</button>
    </div>`;
  });

  document.getElementById("list").innerHTML = html;
}

function del(i){
  bookings.splice(i,1);
  show();
}

function edit(i){
  let newDate = prompt("عدل التاريخ:", bookings[i].date);
  if(newDate){
    bookings[i].date = newDate;
    show();
  }
}

function result(){
  let r = ["طبيعي","ضعف بسيط","يحتاج مراجعة"][Math.floor(Math.random()*3)];
  document.getElementById("res").innerText = "النتيجة: " + r;

  document.getElementById("doctorMsg").innerText =
  "يرجى زيارة الطبيب للفحص عن كثب";
}

</script>

</body>
</html>
