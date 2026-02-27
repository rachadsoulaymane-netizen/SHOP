<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>متجر فاخر</title>
<style>
body { font-family: Arial, sans-serif; margin:0; padding:0; background:#f5f5f5; }
header { background:#111; color:#fff; text-align:center; padding:20px 0; }
header h1 { margin:0; }
nav a { color:#fff; margin:0 10px; text-decoration:none; font-weight:bold; }
.products { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:20px; padding:30px; }
.product-card { background:#fff; border-radius:10px; overflow:hidden; box-shadow:0 5px 15px rgba(0,0,0,0.1); text-align:center; padding-bottom:15px; }
.product-card img { width:100%; height:200px; object-fit:cover; }
.product-card h2 { margin:10px 0 5px 0; }
.product-card .price { color:#f39c12; font-weight:bold; margin-bottom:10px; }
.product-card a { display:inline-block; padding:8px 20px; background:#f39c12; color:#fff; border-radius:6px; text-decoration:none; font-weight:bold; }
.product-card a:hover { background:#d35400; }
footer { text-align:center; padding:20px; background:#111; color:#fff; }
</style>
</head>
<body>

<header>
<h1>متجر فاخر</h1>
<nav>
<a href="#">الرئيسية</a>
<a href="#">اتصل بنا</a>
</nav>
</header>

<main>
<section class="products">

<div class="product-card">
<img src="https://source.unsplash.com/400x300/?fashion,bag" alt="حقيبة أنيقة">
<h2>حقيبة أنيقة</h2>
<div class="price">450 درهم</div>
<a href="https://wa.me/212600000000?text=مرحبا، أريد شراء الحقيبة الأنيقة">اشتري عبر واتساب</a>
</div>

<div class="product-card">
<img src="https://source.unsplash.com/400x300/?shoes,fashion" alt="أحذية رياضية">
<h2>أحذية رياضية</h2>
<div class="price">320 درهم</div>
<a href="https://wa.me/212600000000?text=مرحبا، أريد شراء الأحذية الرياضية">اشتري عبر واتساب</a>
</div>

<div class="product-card">
<img src="https://source.unsplash.com/400x300/?watch,luxury" alt="ساعة فاخرة">
<h2>ساعة فاخرة</h2>
<div class="price">950 درهم</div>
<a href="https://wa.me/212600000000?text=مرحبا، أريد شراء الساعة الفاخرة">اشتري عبر واتساب</a>
</div>

<div class="product-card">
<img src="https://source.unsplash.com/400x300/?jewelry,ring" alt="خاتم مميز">
<h2>خاتم مميز</h2>
<div class="price">580 درهم</div>
<a href="https://wa.me/212600000000?text=مرحبا، أريد شراء الخاتم المميز">اشتري عبر واتساب</a>
</div>

</section>
</main>

<footer>
&copy; 2026 جميع الحقوق محفوظة لمتجر فاخر
</footer>

</body>
</html>
