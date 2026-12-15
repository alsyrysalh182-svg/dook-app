
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DOOK</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f5f9;
  text-align: center;
}
header {
  background: #222b50;
  color: white;
  padding: 28px;
  font-size: 34px;
  font-weight: bold;
}
main {
  padding: 80px 20px;
}
h1 {
  color: #222b50;
  font-size: 30px;
}
p {
  color: #666;
  font-size: 19px;
}
button {
  background: #5268df;
  color: white;
  border: none;
  padding: 16px 40px;
  border-radius: 12px;
  font-size: 19px;
}
</style>
</head>
<body>
<header>DOOK</header>
<main>
<h1>أهلاً بك في دوك 👋</h1>
<p>مكانك يبدأ من هنا!</p>
<button onclick="alert('أهلاً بك في DOOK!')">
ابدأ الآن
</button>
</main>
<div id="login-page" style="display:none; padding:30px; text-align:center; direction:rtl;">
  <h1>مرحباً بك في DOOK</h1>
  <p>سجّل دخولك للمتابعة</p>

  <input type="email" placeholder="البريد الإلكتروني"
  style="padding:12px; width:90%; margin:10px;">

  <input type="password" placeholder="كلمة المرور"
  style="padding:12px; width:90%; margin:10px;">

  <button onclick="alert('أهلاً بك في DOOK')"
  style="padding:12px 30px; background:#2563eb; color:white; border:0; border-radius:8px;">
  تسجيل الدخول
  </button>
</div>

<script>
document.querySelector('button')?.addEventListener('click', function() {
  document.getElementById('login-page').style.display = 'block';
});
</script></body>
</html>
