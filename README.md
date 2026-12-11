<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>باقات WE</title>
<meta name="theme-color" content="#0b1220">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#0b1220;--card:#16213a;--card2:#1c2947;--line:#25324f;--txt:#eef2fa;--muted:#93a1bd;--acc:#3ddc84;--acc2:#7c9cff}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;font-family:Tajawal,system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--txt);
 background:radial-gradient(1100px 520px at 80% -10%,#1b2b4d 0%,var(--bg) 55%) no-repeat,var(--bg);min-height:100vh}
header{display:flex;align-items:center;gap:10px;padding:14px 16px;border-bottom:1px solid var(--line);
 background:rgba(11,18,32,.86);backdrop-filter:blur(12px);position:sticky;top:0;z-index:10}
.logo{width:40px;height:40px;border-radius:12px;display:grid;place-items:center;font-weight:800;color:#04140b;
 background:linear-gradient(135deg,var(--acc),#a8ff60);font-size:15px}
h1{font-size:17px;margin:0}
header p{margin:0;font-size:12px;color:var(--muted)}
main{max-width:1100px;margin:0 auto;padding:14px}
.tabs{display:flex;gap:8px;background:#0e1729;border:1px solid var(--line);border-radius:14px;padding:5px;margin-bottom:14px}
.tabs button{flex:1;background:none;border:0;color:var(--muted);font-family:inherit;font-size:14px;font-weight:500;
 padding:11px 8px;border-radius:10px;cursor:pointer}
.tabs button.on{background:var(--card2);color:var(--txt);font-weight:800;box-shadow:0 0 0 1px var(--line) inset}
.panel{display:none}
.panel.on{display:block}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:16px;margin-bottom:12px}
.card h2{font-size:16px;margin:0 0 4px}
.card .sub{color:var(--muted);font-size:12.5px;line-height:1.7;margin-bottom:12px}
.open{display:flex;align-items:center;justify-content:center;gap:8px;width:100%;text-decoration:none;
 background:linear-gradient(135deg,var(--acc),#25c06a);color:#04140b;border-radius:14px;padding:15px;
 font-weight:800;font-size:16px}
.hint{color:var(--muted);font-size:11.5px;margin-top:9px;text-align:center}
.note{color:var(--muted);font-size:12.5px;line-height:1.8}
footer{color:var(--muted);font-size:11px;text-align:center;padding:16px 10px 24px}
</style>
</head>
<body>
<header>
  <span class="logo">WE</span>موقع باقات WE — تبويبين: حجز باقات يوم 16، وإضافة الباقات.
  <div><h1>باقات WE</h1><p>حجز وإضافة الباقات — نفس الشيت</p></div>
</header>
<main>
  <div class="tabs">
    <button class="on" data-tab="book">🎫 حجز باقات يوم 16</button>
    <button data-tab="add">➕ إضافة الباقات</button>
  </div>

  <section class="panel on" id="panel-book">
    <div class="card">
      <h2>حجز باقات يوم 16</h2>
      <div class="sub">تسجيل حجز على خطوط يوم 16: تختار الخط (مع عدد الأماكن الفاضية والجيجات المتبقية)، الاسم، الرقم، الجيجا، الدفع، والملاحظة. بيتسجل في تاب «حجز يوم 16».</div>
      <a class="open" href="https://script.google.com/macros/s/AKfycbx7mAvPeL5bl-jMSnL-6jrux3RK-irjyI1mGzja5WcIzAl11836p_K4CTf8h3Yt8KTmdA/exec" target="_blank" rel="noopener">افتح تطبيق الحجز ↗</a>
      <div class="hint">لو جوجل رفضت العرض جوه الصفحة، الزرار ده بيفتحه في تاب لوحده.</div>
    </div>
    <div class="card note">جوجل بتمنع عرض تطبيقات Apps Script داخل صفحة تانية (iframe)، فالتطبيق بيفتح في تاب لوحده من الزرار اللي فوق.</div>
  </section>

  <section class="panel" id="panel-add">
    <div class="card">
      <h2>إضافة الباقات</h2>
      <div class="sub">تسجيل باقة جديدة على خط: تختار يوم 1 أو يوم 16، الخط، الاسم، الرقم، الجيجا، الدفع، والملاحظة. بيتسجل في بلوك الخط في التاب الصح.</div>
      <a class="open" href="https://script.google.com/macros/s/AKfycbzgCaoli7eVJ6Hsd-OKjDqovRn2J75mAZbIZNXbUCSSYuIxJd4GTiBrnWCPxPyPYMyH/exec" target="_blank" rel="noopener">افتح تطبيق إضافة الباقات ↗</a>
      <div class="hint">لو جوجل رفضت العرض جوه الصفحة، الزرار ده بيفتحه في تاب لوحده.</div>
    </div>
    <div class="card note">جوجل بتمنع عرض تطبيقات Apps Script داخل صفحة تانية (iframe)، فالتطبيق بيفتح في تاب لوحده من الزرار اللي فوق.</div>
  </section>
  <footer>الأدوات دي بتشتغل بحساب جوجل المالك — بتفتح على طول لو إنت مسجل دخول.</footer>
</main>
<script>
document.querySelectorAll('.tabs button').forEach(function(b){
  b.addEventListener('click', function(){
    document.querySelectorAll('.tabs button').forEach(function(x){x.classList.remove('on')});
    document.querySelectorAll('.panel').forEach(function(x){x.classList.remove('on')});
    b.classList.add('on');
    document.getElementById('panel-'+b.dataset.tab).classList.add('on');
    window.scrollTo({top:0,behavior:'smooth'});
  });
});
</script>
</body>
</html>
