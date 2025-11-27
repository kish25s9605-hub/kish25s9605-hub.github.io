<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>정하기 게임 - 룰렛</title>
<style>
body {margin:0;font-family:"Pretendard","Noto Sans KR",sans-serif;background:#fff;color:#000;text-align:center;}
header {padding:20px;background:#f0f0f0;border-bottom:3px solid #000;font-size:28px;font-weight:bold;}
h2 {margin:15px 0;}
.menu-btn {width:80%;max-width:280px;padding:15px;margin:15px auto;border:none;border-radius:12px;font-size:20px;background:#000;color:white;cursor:pointer;display:block;transition:0.25s;}
.menu-btn:hover {background:#333;transform:scale(1.05);}
.name-input {margin:5px;padding:10px;width:70%;max-width:250px;border-radius:8px;border:1px solid #000;font-size:16px;}
.roulette-container {margin:30px auto;width:300px;height:300px;position:relative;}
#rouletteCanvas {width:100%;height:100%;border-radius:50%;transition: transform 4s cubic-bezier(0.33,1,0.68,1);}
.pointer {width:0;height:0;border-top:20px solid transparent;border-bottom:20px solid transparent;border-right:50px solid red;position:absolute;top:calc(50% - 20px);left:-50px;}
#rouletteResult {margin-top:20px;font-size:22px;font-weight:bold;}
</style>
</head>
<body>

<header>정하기 게임 - 룰렛</header>

<h2>이름을 입력하세요 (최소2명 최대10명)</h2>
<div id="nameInputs">
  <input class="name-input" id="r1" placeholder="이름 1">
  <input class="name-input" id="r2" placeholder="이름 2">
  <input class="name-input" id="r3" placeholder="이름 3">
  <input class="name-input" id="r4" placeholder="이름 4">
  <input class="name-input" id="r5" placeholder="이름 5">
  <input class="name-input" id="r6" placeholder="이름 6">
  <input class="name-input" id="r7" placeholder="이름 7">
  <input class="name-input" id="r8" placeholder="이름 8">
  <input class="name-input" id="r9" placeholder="이름 9">
  <input class="name-input" id="r10" placeholder="이름 10">
</div>

<button class="menu-btn" onclick="spinRoulette()">🎯 룰렛 돌리기</button>

<div class="roulette-container">
  <canvas id="rouletteCanvas" width="300" height="300"></canvas>
  <div class="pointer"></div>
</div>

<div id="rouletteResult"></div>

<script>
// 룰렛 색상
const rColors=["#27ae60","#c0392b","#f1c40f","#2980b9","#e67e22","#9b59b6","#1abc9c","#e74c3c","#f39c12","#34495e"];
let rNames=[];

function drawRoulette(names){
  rNames = names;
  const c=document.getElementById("rouletteCanvas");
  const ctx=c.getContext("2d");
  const len=names.length;
  const arc=(2*Math.PI)/len;
  ctx.clearRect(0,0,c.width,c.height);
  for(let i=0;i<len;i++){
    ctx.beginPath();
    ctx.fillStyle=rColors[i];
    ctx.moveTo(c.width/2,c.height/2);
    ctx.arc(c.width/2,c.height/2,c.width/2,arc*i,arc*(i+1));
    ctx.fill();
    ctx.save();
    ctx.translate(c.width/2,c.height/2);
    ctx.rotate(arc*(i+0.5));
    ctx.fillStyle="#000";
    ctx.font="14px Pretendard";
    ctx.fillText(names[i],c.width/4,5);
    ctx.restore();
  }
}

function spinRoulette(){
  let names=[];
  for(let i=1;i<=10;i++){
    let val=document.getElementById("r"+i).value.trim();
    if(val) names.push(val);
  }
  if(names.length<2){alert("최소 2명을 입력하세요."); return;}
  drawRoulette(names);

  const len=names.length;
  const winnerIndex=Math.floor(Math.random()*len);
  const arcDeg=360/len;
  // 왼쪽 방향 핀이 가리키도록 회전 (0deg 기준 오른쪽, 왼쪽은 180deg)
  const rotateDeg=360*5 + 180 - winnerIndex*arcDeg - arcDeg/2;
  const canvas=document.getElementById("rouletteCanvas");
  canvas.style.transition="transform 4s cubic-bezier(0.33,1,0.68,1)";
  canvas.style.transform=`rotate(${rotateDeg}deg)`;

  setTimeout(()=>{
    document.getElementById("rouletteResult").innerHTML=`🎉 결과: ${names[winnerIndex]}`;
  },4000);
}
</script>

</body>
</html>
