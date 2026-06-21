<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>To-Do List App</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h1>To-Do List</h1>

    <div class="input-section">
        <input type="text" id="taskInput" placeholder="Enter a task...">
        <button id="addBtn">Add Task</button>
    </div>

    <div class="filters">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="active">Active</button>
        <button class="filter-btn" data-filter="completed">Completed</button>
    </div>

    <ul id="taskList"></ul>
</div>

<script src="script.js"></script>
</body>
</html>
const taskInput = document.getElementById("taskInput");
const addBtn = document.getElementById("addBtn");
const taskList = document.getElementById("taskList");
const filterButtons = document.querySelectorAll(".filter-btn");

let tasks = JSON.parse(localStorage.getItem("tasks")) || [];
let currentFilter = "all";

renderTasks();

// Add Task
addBtn.addEventListener("click", addTask);

taskInput.addEventListener("keypress", (e) => {
    if (e.key === "Enter") {
        addTask();
    }
});

function addTask() {
    const text = taskInput.value.trim();

    if (text === "") return;

    const task = {
        id: Date.now(),
        text,
        completed: false
    };

    tasks.push(task);
    saveTasks();
    renderTasks();

    taskInput.value = "";
}

// Render Tasks
function renderTasks() {

    taskList.innerHTML = "";

    let filteredTasks = tasks;

    if (currentFilter === "active") {
        filteredTasks = tasks.filter(task => !task.completed);
    }

    if (currentFilter === "completed") {
        filteredTasks = tasks.filter(task => task.completed);
    }

    filteredTasks.forEach(task => {

        const li = document.createElement("li");

        li.className = `task ${task.completed ? "completed" : ""}`;
        li.dataset.id = task.id;

        li.innerHTML = `
        <div>
            <input type="checkbox"
                   class="check"
                   ${task.completed ? "checked" : ""}>
            <span>${task.text}</span>
        </div>

        <div class="actions">
            <button class="edit">Edit</button>
            <button class="delete">Delete</button>
        </div>
        `;

        taskList.appendChild(li);
    });
}

// Event Delegation
taskList.addEventListener("click", (e) => {

    const li = e.target.closest(".task");
    if (!li) return;

    const id = Number(li.dataset.id);

    // Delete
    if (e.target.classList.contains("delete")) {
        tasks = tasks.filter(task => task.id !== id);
    }

    // Edit
    if (e.target.classList.contains("edit")) {

        const task = tasks.find(task => task.id === id);

        const newText = prompt("Edit task:", task.text);

        if (newText !== null && newText.trim() !== "") {
            task.text = newText.trim();
        }
    }

    saveTasks();
    renderTasks();
});

// Complete Task
taskList.addEventListener("change", (e) => {

    if (e.target.classList.contains("check")) {

        const li = e.target.closest(".task");
        const id = Number(li.dataset.id);

        const task = tasks.find(task => task.id === id);

        task.completed = e.target.checked;

        saveTasks();
        renderTasks();
    }
});

// Filters
filterButtons.forEach(btn => {

    btn.addEventListener("click", () => {

        filterButtons.forEach(button =>
            button.classList.remove("active")
        );

        btn.classList.add("active");

        currentFilter = btn.dataset.filter;

        renderTasks();
    });

});

// Local Storage
function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:#f4f4f4;
    font-family:Arial, sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}

.container{
    background:white;
    width:500px;
    padding:30px;
    border-radius:12px;
    box-shadow:0 5px 15px rgba(0,0,0,.15);
}

h1{
    text-align:center;
    margin-bottom:20px;
}

.input-section{
    display:flex;
    gap:10px;
}

input{
    flex:1;
    padding:12px;
    font-size:16px;
    border:1px solid #ccc;
    border-radius:6px;
}

#addBtn{
    padding:12px 18px;
    background:#007bff;
    color:white;
    border:none;
    border-radius:6px;
    cursor:pointer;
}

.filters{
    margin:20px 0;
    display:flex;
    justify-content:center;
    gap:10px;
}

.filter-btn{
    padding:8px 15px;
    border:none;
    background:#ddd;
    border-radius:6px;
    cursor:pointer;
}

.filter-btn.active{
    background:#007bff;
    color:white;
}

#taskList{
    list-style:none;
}

.task{
    display:flex;
    align-items:center;
    justify-content:space-between;
    background:#fafafa;
    padding:12px;
    margin-bottom:10px;
    border-radius:8px;
    border:1px solid #ddd;
}

.task.completed span{
    text-decoration:line-through;
    color:gray;
}

.actions button{
    margin-left:8px;
    border:none;
    padding:7px 12px;
    cursor:pointer;
    border-radius:5px;
}

.edit{
    background:orange;
    color:white;
}

.delete{
    background:red;
    color:white;
}
