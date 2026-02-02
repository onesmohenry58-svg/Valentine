<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Be My Valentine ❤️</title>  
<style>  
body{margin:0;height:100vh;display:flex;justify-content:center;align-items:center;background:linear-gradient(135deg,#ff758c,#ff7eb3);font-family:Arial,sans-serif;overflow:hidden;text-align:center}  
.box{background:white;padding:30px;border-radius:20px;box-shadow:0 10px 25px rgba(0,0,0,0.2)}  
h1{color:#ff4d6d}  
button{padding:12px 25px;font-size:18px;border:none;border-radius:30px;margin:10px;cursor:pointer;position:relative}  
#yesBtn{background-color:#ff4d6d;color:white}  
#noBtn{background-color:gray;color:white;position:absolute}  
#message{margin-top:15px;font-size:20px;color:#ff4d6d;display:none}  
</style>  
</head>  
<body>  
<div class="box">  
<h1>Will you be my Valentine? ❤️</h1>  
<button id="yesBtn">Yes 💖</button>  
<button id="noBtn">No 🙈</button>  
<div id="message">Yaaay! I knew it 😘💘</div>  
</div>  
<script>  
const noBtn=document.getElementById("noBtn");  
const yesBtn=document.getElementById("yesBtn");  
const message=document.getElementById("message");  
noBtn.addEventListener("mouseover",()=>{const x=Math.random()*(window.innerWidth-100);const y=Math.random()*(window.innerHeight-50);noBtn.style.left=x+"px";noBtn.style.top=y+"px"});  
yesBtn.addEventListener("click",()=>{message.style.display="block"});  
</script>  
</body>  
</html>  
