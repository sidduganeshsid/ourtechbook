Now let's add **Local Storage** with minimal JavaScript changes.

Your Todo App will now:

- Save tasks in browser Local Storage.
- Restore tasks after page refresh.
- Save completed / not completed status.
- Delete tasks from Local Storage.

```

<!DOCTYPE html>
<html>
<head>
    <title>My Todo App</title>

    <style>
        body {
            font-family: Arial;
            max-width: 500px;
            margin: 40px auto;
        }

        input, button {
            padding: 8px;
        }

        button {
            cursor: pointer;
        }

        li {
            margin: 12px 0;
        }

        h1 {
            text-align: center;
        }

        .completed {
            text-decoration: line-through;
        }
    </style>
</head>

<body>

    <h1>My Todo List</h1>

    <input type="text" id="taskInput" placeholder="Enter your task">
    <button onclick="addTask()">Add Task</button>

    <h2>Tasks</h2>

    <ul id="taskList"></ul>

    <script>

        let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

        function saveTasks() {
            localStorage.setItem("tasks", JSON.stringify(tasks));
        }

        function displayTasks() {

            let taskList = document.getElementById("taskList");
            taskList.innerHTML = "";

            tasks.forEach((task, index) => {

                let li = document.createElement("li");

                let span = document.createElement("span");
                span.textContent = task.name;

                if (task.completed) {
                    span.classList.add("completed");
                }

                // Complete button
                let completeBtn = document.createElement("button");
                completeBtn.textContent = task.completed ? "Not Complete" : "Complete";

                completeBtn.onclick = function () {
                    tasks[index].completed = !tasks[index].completed;
                    saveTasks();
                    displayTasks();
                };

                // Delete button
                let deleteBtn = document.createElement("button");
                deleteBtn.textContent = "Delete";

                deleteBtn.onclick = function () {
                    tasks.splice(index, 1);
                    saveTasks();
                    displayTasks();
                };

                li.appendChild(span);
                li.appendChild(completeBtn);
                li.appendChild(deleteBtn);

                taskList.appendChild(li);

            });

        }

        function addTask() {

            let input = document.getElementById("taskInput");
            let name = input.value.trim();

            if (name === "") {
                alert("Please enter a task");
                return;
            }

            tasks.push({
                name: name,
                completed: false
            });

            saveTasks();
            displayTasks();

            input.value = "";

        }

        // Load saved tasks when page opens
        displayTasks();

    </script>

</body>
</html>

```

### **How Local Storage works**

| Method                   | Purpose                     |
| ------------------------ | --------------------------- |
| `localStorage.setItem()` | Save data                   |
| `localStorage.getItem()` | Retrieve data               |
| `JSON.stringify()`       | Convert JS data into string |
| `JSON.parse()`           | Convert string into JS data |
| `splice()`               | Remove task from array      |

### **Example stored data**

Your browser stores something like this:

```
[
  {
    "name": "Learn HTML",
    "completed": true
  },
  {
    "name": "Learn JavaScript",
    "completed": false
  }
]
```

**Important:** Local Storage stores data in the current browser and origin. It doesn't automatically sync between devices or users.

You've now built a basic CRUD application with persistent browser storage!