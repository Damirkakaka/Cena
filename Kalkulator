<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Калькулятор строительных работ</title>
<style>
body { font-family: Arial, sans-serif; background:#f0f0f0; margin:0; padding:20px; }
.container { max-width:700px; margin:auto; background:#fff; padding:20px; border-radius:8px; box-shadow:0 0 10px rgba(0,0,0,0.1); }
h2 { text-align:center; }
label { display:block; margin-top:10px; }
input, select { width:100%; padding:8px; margin-top:5px; }
button { width:100%; padding:12px; margin-top:15px; background:#1f6ae1; color:#fff; border:none; font-size:16px; cursor:pointer; }
#result { font-weight:bold; margin-top:15px; text-align:center; font-size:18px; }
</style>
</head>
<body>
<div class="container">
<h2>Расчёт стоимости строительных работ</h2>

<label>Тип работы</label>
<select id="type">
  <option value="40">Кровля</option>
  <option value="30">Фасад</option>
  <option value="28">Терраса</option>
  <option value="35">Баня</option>
  <option value="32">Пристройка</option>
</select>

<label>Площадь (м²)</label>
<input type="number" id="area" placeholder="Например: 100">

<h3>Подпункты</h3>
<label><input type="checkbox" class="opt" value="8"> Демонтаж черепицы</label>
<label><input type="checkbox" class="opt" value="6"> Демонтаж рубероида</label>
<label><input type="checkbox" class="opt" value="9"> Демонтаж фальца</label>
<label><input type="checkbox" class="opt" value="6"> Демонтаж шиферной крыши</label>
<label><input type="checkbox" class="opt" value="12"> Утепление</label>
<label><input type="checkbox" class="opt" value="10"> Стропила</label>
<label><input type="checkbox" class="opt" value="12"> Листы</label>
<label><input type="checkbox" class="opt" value="15"> Черепица</label>
<label><input type="checkbox" class="opt" value="10"> Рубероид</label>
<label><input type="checkbox" class="opt" value="8"> Установка окон</label>

<label>Уклон крыши</label>
<select id="slope">
  <option value="0">до 20°</option>
  <option value="5">20–35°</option>
  <option value="10">35–50°</option>
  <option value="15">более 50°</option>
</select>

<label>Высота до конька</label>
<select id="height">
  <option value="0">до 2 м</option>
  <option value="5">2–4 м</option>
  <option value="10">4–6 м</option>
  <option value="15">более 6 м</option>
</select>

<label>Расстояние от Маарду</label>
<select id="distance">
  <option value="0">до 10 км</option>
  <option value="80">20 км</option>
  <option value="150">40 км</option>
  <option value="220">60 км</option>
  <option value="300">80 км</option>
  <option value="400">100+ км</option>
</select>

<label>Материалы</label>
<select id="material">
  <option value="0">Клиент предоставляет</option>
  <option value="300">Мы покупаем и доставляем</option>
</select>

<button onclick="calc()">Рассчитать стоимость</button>

<div id="result">Ориентировочная стоимость: —</div>
<p style="font-size:12px; color:#555;">⚠️ Цена указана только за работу. Материалы не входят, если не выбрана доставка.</p>
</div>

<script>
function calc() {
  var area = Number(document.getElementById("area").value);
  if(!area || area <=0) { alert("Введите площадь"); return; }
  var base = Number(document.getElementById("type").value);
  var slope = Number(document.getElementById("slope").value);
  var height = Number(document.getElementById("height").value);
  var distance = Number(document.getElementById("distance").value);
  var material = Number(document.getElementById("material").value);
  var extras = 0;
  document.querySelectorAll(".opt").forEach(o => { if(o.checked) extras += Number(o.value); });
  var total = (base + extras + slope + height) * area + distance + material;
  document.getElementById("result").innerHTML = "Ориентировочная стоимость: " + total + " €";
}
</script>
</body>
</html>
