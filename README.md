<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<title>Список задач</title>

<style>
body{
font-family: Arial;
margin:40px;
}

button{
margin-left:5px;
}

li{
margin:5px 0;
}
</style>

</head>
<body>

<h2>Список задач</h2>

<form id="taskForm">
<input type="text" id="taskInput" placeholder="Введіть задачу">
<button type="submit">Add</button>
</form>

<ul id="taskList"></ul>


<h2>Лічильник</h2>

<p id="counter">0</p>




<script>

const form = document.getElementById("taskForm");
const input = document.getElementById("taskInput");
const list = document.getElementById("taskList");
const counterText = document.getElementById("counter");
let count = 0;
form.addEventListener("submit", function(event){

event.preventDefault();

const text = input.value.trim();

if(text === "") return;

const li = document.createElement("li");
li.textContent = text;

const removeBtn = document.createElement("button");
removeBtn.textContent = "Remove";

li.appendChild(removeBtn);
list.appendChild(li);

input.value = "";
count++;
counterText.textContent = count;

});


list.addEventListener("click", function(event){

if(event.target.tagName === "BUTTON"){

const li = event.target.closest("li");
li.remove();

}



});

</script>

</body>
</html>
