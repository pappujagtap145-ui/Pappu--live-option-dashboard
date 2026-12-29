# Pappu--live-option-dashboard.  <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PAPPU LIVE OPTION DASHBOARD</title>

<style>
body {
  background:#101827;
  color:white;
  font-family:Arial;
  padding:15px;
}
h2 {
  text-align:center;
  color:#00e5a0;
}
.card {
  background:#1d2b40;
  padding:18px;
  margin:15px 0;
  border-radius:12px;
}
.value {
  font-size:25px;
  color:#00e5a0;
}
button {
  background:#00c98b;
  padding:12px;
  border:0;
  border-radius:8px;
  width:100%;
  font-size:16px;
}
.small {
  color:#bbb;
  font-size:12px;
}
</style>
</head>

<body>

<h2>PAPPU LIVE OPTION DASHBOARD</h2>

<div class="card">
<h3>NIFTY 50</h3>
<div class="value">+33% Positive</div>
<p>ATM Cost: 98</p>
<p>ATM Change: -16 (-14%)</p>
</div>

<div class="card">
<h3>BANK NIFTY</h3>
<div class="value">+30% Positive</div>
<p>ATM Cost: 300</p>
<p>ATM Change: -89 (-23%)</p>
</div>

<div class="card">
<h3>SENSEX</h3>
<div class="value">+20% Positive</div>
<p>ATM Cost: 706</p>
<p>ATM Change: -52 (-7%)</p>
</div>

<div class="card">
<h3>MARKET SIGNAL</h3>
<p>Market Trend: BULLISH</p>
<p class="small">हा डेमो डेटा आहे. Live Market Data नाही.</p>
</div>

<button onclick="location.reload()">REFRESH DASHBOARD</button>

</body>
</html>
