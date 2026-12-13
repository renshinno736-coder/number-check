# number-check

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>番号チェック管理</title>
<style>
body {
  background:#111827;
  color:white;
  font-family:sans-serif;
  padding:20px;
}
h2{text-align:center}
.box {
  background:#263449;
  padding:15px;
  border-radius:12px;
  margin-bottom:15px;
}
input {
  padding:12px;
  border-radius:8px;
  border:0;
  width:65%;
}
button {
  padding:10px;
  border:0;
  border-radius:8px;
  background:#38bdf8;
  margin:4px;
}
.item {
  background:#263449;
  padding:13px;
  margin:8px 0;
  border-radius:9px;
  display:flex;
  justify-content:space-between;
}
.done {opacity:.5}
</style>
</head>
<body>

<h2>番号チェック管理</h2>

<div class="box">
  <input id="num" placeholder="番号を入力">
  <button onclick="add()">追加</button>
</div>

<div class="box">
  <input id="search" placeholder="検索" oninput="render()">
  <p id="progress">登録数：0</p>
  <p id="doneCount">チェック済み：0</p>
</div>

<div id="list"></div>

<script>
let data=JSON.parse(
 localStorage.getItem("numberData")||"[]"
);

function save(){
 localStorage.setItem(
  "numberData",JSON.stringify(data)
 );
 render();
}

function add(){
 let n=document.getElementById("num").value.trim();
 if(!n)return;
 if(data.some(x=>x.num===n)){
  alert("登録済みです");
  return;
 }
 data.push({num:n,done:false});
 document.getElementById("num").value="";
 save();
}

function toggle(i){
 data[i].done=!data[i].done;
 save();
}

function removeItem(i){
 data.splice(i,1);
 save();
}

function render(){
 let q=document.getElementById("search").value;
 let list=document.getElementById("list");
 let done=data.filter(x=>x.done).length;

 document.getElementById("progress").textContent=
 "登録数："+data.length;
 document.getElementById("doneCount").textContent=
 "チェック済み："+done;

 list.innerHTML="";

 data.forEach((x,i)=>{
  if(!x.num.includes(q))return;
  let div=document.createElement("div");
  div.className="item"+(x.done?" done":"");

  let label=document.createElement("span");
  label.textContent=x.num;

  let check=document.createElement("input");
  check.type="checkbox";
  check.checked=x.done;
  check.onchange=()=>toggle(i);

  let del=document.createElement("button");
  del.textContent="削除";
  del.onclick=()=>removeItem(i);

  div.append(label,check,del);
  list.append(div);
 });
}

render();
</script>
</body>
</html>
