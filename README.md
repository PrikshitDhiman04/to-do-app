To-Do List Project

This is a basic **To-Do List web app** made using HTML, CSS, and JavaScript.  
The project allows users to add and delete tasks and helps in understanding JavaScript basics like DOM manipulation and event handling.

This project was created for practice and learning purposes.


 Features

- Add new tasks
- Delete tasks
- Simple and easy to use interface
- Updates instantly without refreshing the page



Technologies Used

- HTML
- CSS
- JavaScript

Project Files
--html --

[index1.html](https://github.com/user-attachments/files/24902314/index1.html)

-- css -- [style1.css](https://github.com/user-attachments/files/24902320/style1.css)

---js--[script.js](https://github.com/user-attachments/files/24902324/script.js)
document.addEventListener("DOMContentLoaded", () => {
  const todoInput = document.getElementById("todo-input");  // grab all elements by id
  const addTaskButton = document.getElementById("add-task-btn");
  const todoList = document.getElementById("todo-list");

  let tasks = JSON.parse(localStorage.getItem("tasks")) || [];  // checks if something is already there

  tasks.forEach((task) => renderTask(task));

  addTaskButton.addEventListener("click", () => {
    const taskText = todoInput.value.trim();
    if (taskText === "") return;

    const newTask = { //creating new object
      id: Date.now(),
      text: taskText,
      completed: false, 
    };
    tasks.push(newTask);
    saveTasks();
    renderTask(newTask);
    todoInput.value = ""; // clears the input at last
    console.log(tasks);
  });

  function renderTask(task) {
    const li = document.createElement("li");
    li.setAttribute("data-id", task.id);
    if (task.completed) li.classList.add("completed");
    li.innerHTML = `
    <span> ${task.text}</span>
    <button>delete</button>
    `;
    li.addEventListener("click", (e) => {
      if (e.target.tagName === "BUTTON") return;
      task.completed = !task.completed;
      li.classList.toggle("completed");
      saveTasks();
    });

    li.querySelector("button").addEventListener("click", (e) => {
      e.stopPropagation(); // prevent toggle from firing
      tasks = tasks.filter((t) => t.id !== task.id); // all li should come back in array except where id matches(remove one task).
      li.remove();
      saveTasks();
    });
    todoList.appendChild(li);
  }

  function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
  }
});


