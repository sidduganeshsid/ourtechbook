Now let's make your Todo App fully functional using **HTML + minimal CSS + vanilla JavaScript**.

### **Features**

- Add tasks
- Complete / Not Complete toggle
- Delete tasks
- Empty task validation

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

        function addTask() {

            let input = document.getElementById("taskInput");
            let task = input.value.trim();

            if (task === "") {
                alert("Please enter a task");
                return;
            }

            let li = document.createElement("li");

            let span = document.createElement("span");
            span.textContent = task;

            // Complete button
            let completeBtn = document.createElement("button");
            completeBtn.textContent = "Complete";

            completeBtn.onclick = function () {

                span.classList.toggle("completed");

                if (span.classList.contains("completed")) {
                    completeBtn.textContent = "Not Complete";
                } else {
                    completeBtn.textContent = "Complete";
                }

            };

            // Delete button
            let deleteBtn = document.createElement("button");
            deleteBtn.textContent = "Delete";

            deleteBtn.onclick = function () {
                li.remove();
            };

            li.appendChild(span);
            li.appendChild(completeBtn);
            li.appendChild(deleteBtn);

            document.getElementById("taskList").appendChild(li);

            input.value = "";

        }

    </script>

</body>
</html>

```

### **JavaScript concepts used**

| Concept              | Usage                   |
| -------------------- | ----------------------- |
| `getElementById()`   | Select HTML elements    |
| `createElement()`    | Create task elements    |
| `textContent`        | Set task text           |
| `onclick`            | Handle button clicks    |
| `appendChild()`      | Add tasks to the list   |
| `classList.toggle()` | Toggle completed status |
| `remove()`           | Delete tasks            |
| `trim()`             | Remove extra spaces     |

### **Your learning progression**



HTML

&#x20;→&#x20;

CSS

&#x20;→&#x20;

JavaScript DOM



**Next challenge:** Try adding a feature to display Total Tasks, Completed Tasks and Pending Tasks. This will help you practise JavaScript variables, functions and DOM manipulation.