<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Oscarblox Key System</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
  margin:0;
  height:100vh;
  background:linear-gradient(135deg,#050514,#0a0a25);
  display:flex;
  justify-content:center;
  align-items:center;
  font-family:Arial, Helvetica, sans-serif;
  color:white;
}

.container{
  width:90%;
  max-width:420px;
  background:#0f1020;
  border-radius:20px;
  padding:25px;
  text-align:center;
  box-shadow:0 0 40px rgba(0,200,255,0.35);
  animation:fade 1s ease;
}

h1{
  color:#00c8ff;
  text-shadow:0 0 15px #00c8ff;
  margin-bottom:10px;
}

p{
  opacity:0.8;
}

input{
  width:100%;
  padding:15px;
  margin-top:20px;
  font-size:20px;
  border:none;
  border-radius:12px;
  background:#1b1c33;
  color:#00ffcc;
  text-align:center;
  letter-spacing:3px;
}

button{
  width:100%;
  padding:15px;
  margin-top:15px;
  font-size:18px;
  font-weight:bold;
  border:none;
  border-radius:12px;
  cursor:pointer;
  background:#00c8ff;
  color:black;
  box-shadow:0 0 15px #00c8ff;
  transition:0.2s;
}

button:hover{
  transform:scale(1.05);
}

.copy{
  background:#00ffcc;
  box-shadow:0 0 15px #00ffcc;
}

.success{
  margin-top:15px;
  color:#00ffcc;
  display:none;
}

@keyframes fade{
  from{opacity:0; transform:translateY(20px)}
  to{opacity:1; transform:translateY(0)}
}
</style>
</head>

<body>

<div class="container">
  <h1>🔑 OSCARBLOX KEY</h1>
  <p>Tu key ya fue generada automáticamente</p>

  <input id="keyBox" readonly>

  <button class="copy" onclick="copyKey()">📋 COPIAR KEY</button>

  <div class="success" id="msg">✅ Key copiada</div>
</div>

<script>
const KEY = "11003"; // CAMBIA TU KEY AQUI

// Colocar la key automáticamente
document.getElementById("keyBox").value = KEY;

function copyKey(){
  const box = document.getElementById("keyBox");
  box.select();
  box.setSelectionRange(0, 99999);
  navigator.clipboard.writeText(box.value);

  document.getElementById("msg").style.display = "block";
  setTimeout(()=>{
    document.getElementById("msg").style.display = "none";
  },2000);
}
</script>

</body>
</html>
