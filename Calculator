<!DOCTYPE html>
<html>
<head>
  <title>Multi Calculator</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; margin: 20px; }
    select, input, button { padding: 8px; margin: 5px; }
    .section { margin: 20px auto; border: 1px solid #ccc; padding: 15px; border-radius: 10px; max-width: 400px; }
  </style>
</head>
<body>
  <h1>Multi Calculator</h1>

  <!-- Choose calculator -->
  <select id="calcType" onchange="showCalc()">
    <option value="basic">Basic Numbers</option>
    <option value="time">Time Difference</option>
    <option value="days">Days Between Dates</option>
    <option value="currency">Currency Converter</option>
  </select>

  <!-- Basic Calculator -->
  <div id="basic" class="section">
    <h2>Basic Calculator</h2>
    <input type="number" id="num1" placeholder="First number">
    <input type="number" id="num2" placeholder="Second number"><br>
    <button onclick="basicCalc('+')">+</button>
    <button onclick="basicCalc('-')">-</button>
    <button onclick="basicCalc('*')">×</button>
    <button onclick="basicCalc('/')">÷</button>
    <h3 id="basicResult">Result: </h3>
  </div>

  <!-- Time Calculator -->
  <div id="time" class="section" style="display:none;">
    <h2>Time Difference</h2>
    <input type="time" id="time1">
    <input type="time" id="time2"><br>
    <button onclick="timeDiff()">Calculate</button>
    <h3 id="timeResult">Result: </h3>
  </div>

  <!-- Days Calculator -->
  <div id="days" class="section" style="display:none;">
    <h2>Days Between Dates</h2>
    <input type="date" id="date1">
    <input type="date" id="date2"><br>
    <button onclick="daysDiff()">Calculate</button>
    <h3 id="daysResult">Result: </h3>
  </div>

  <!-- Currency Converter -->
  <div id="currency" class="section" style="display:none;">
    <h2>Currency Converter</h2>
    <input type="number" id="amount" placeholder="Amount">
    <select id="curr">
      <option value="usd">USD to INR</option>
      <option value="inr">INR to USD</option>
    </select><br>
    <button onclick="currencyConvert()">Convert</button>
    <h3 id="currResult">Result: </h3>
  </div>

  <script>
    function showCalc() {
      let type = document.getElementById("calcType").value;
      document.getElementById("basic").style.display = "none";
      document.getElementById("time").style.display = "none";
      document.getElementById("days").style.display = "none";
      document.getElementById("currency").style.display = "none";
      document.getElementById(type).style.display = "block";
    }

    function basicCalc(op) {
      let n1 = parseFloat(document.getElementById("num1").value);
      let n2 = parseFloat(document.getElementById("num2").value);
      let result;
      if (op === "+") result = n1 + n2;
      if (op === "-") result = n1 - n2;
      if (op === "*") result = n1 * n2;
      if (op === "/") result = n1 / n2;
      document.getElementById("basicResult").innerText = "Result: " + result;
    }

    function timeDiff() {
      let t1 = document.getElementById("time1").value.split(":");
      let t2 = document.getElementById("time2").value.split(":");
      let d1 = new Date(0,0,0, t1[0], t1[1]);
      let d2 = new Date(0,0,0, t2[0], t2[1]);
      let diff = Math.abs(d2 - d1);
      let h = Math.floor(diff / 1000 / 60 / 60);
      let m = Math.floor((diff / 1000 / 60) % 60);
      document.getElementById("timeResult").innerText = `Difference: ${h}h ${m}m`;
    }

    function daysDiff() {
      let d1 = new Date(document.getElementById("date1").value);
      let d2 = new Date(document.getElementById("date2").value);
      let diff = Math.abs(d2 - d1);
      let days = diff / (1000 * 60 * 60 * 24);
      document.getElementById("daysResult").innerText = "Days: " + days;
    }

    function currencyConvert() {
      let amt = parseFloat(document.getElementById("amount").value);
      let type = document.getElementById("curr").value;
      let result;
      // Example fixed rate (1 USD = 83 INR approx)
      if (type === "usd") result = amt * 83 + " INR";
      if (type === "inr") result = (amt / 83).toFixed(2) + " USD";
      document.getElementById("currResult").innerText = "Result: " + result;
    }
  </script>
</body>
</html>
