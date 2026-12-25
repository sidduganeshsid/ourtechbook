Here is a beginner-friendly **HTML + JavaScript Todo App** with no CSS.

Features:

- Add a task.
- Mark task as Complete.
- Mark task as Not Complete.
- Delete a task.

```

<!DOCTYPE html>
<html>
<head>
    <title>My Todo App</title>
</head>
<body>

    <h1>My Todo App</h1>

    <input type="text" id="taskInput" placeholder="Enter your task">
    <button onclick="addTask()">Add Task</button>

    <h2>Task List</h2>

    <ul id="taskList"></ul>

    <script>
        function addTask() {
            let input = document.getElementById("taskInput");
            let task = input.value;

            if (task === "") {
                alert("Please enter a task");
                return;
            }

            let li = document.createElement("li");

            let taskText = document.createElement("span");
            taskText.textContent = task;

            // Complete / Not Complete button
            let completeBtn = document.createElement("button");
            completeBtn.textContent = "Not Complete";

            completeBtn.onclick = function () {
                if (completeBtn.textContent === "Not Complete") {
                    completeBtn.textContent = "Complete";
                } else {
                    completeBtn.textContent = "Not Complete";
                }
            };

            // Delete button
            let deleteBtn = document.createElement("button");
            deleteBtn.textContent = "Delete";

            deleteBtn.onclick = function () {
                li.remove();
            };

            li.appendChild(taskText);
            li.appendChild(completeBtn);
            li.appendChild(deleteBtn);

            document.getElementById("taskList").appendChild(li);

            input.value = "";
        }
    </script>

</body>
</html>

```

### **How it works**

| JavaScript         | Purpose                        |
| ------------------ | ------------------------------ |
| `getElementById()` | Select HTML element            |
| `createElement()`  | Create new HTML element        |
| `textContent`      | Set element text               |
| `onclick`          | Handle button click            |
| `appendChild()`    | Add element to another element |
| `remove()`         | Delete an element              |

**Practice challenge:** Try adding a task counter that displays:

- Total tasks
- Completed tasks
- Pending tasks

This will help you understand DOM manipulation and JavaScript events.