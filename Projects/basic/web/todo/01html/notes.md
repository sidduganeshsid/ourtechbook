Here is a basic **Todo App using only HTML** — no CSS and no JavaScript.

```

<!DOCTYPE html>
<html>
<head>
    <title>HTML Todo App</title>
</head>
<body>

    <h1>My Todo List</h1>

    <form>
        <input type="text" placeholder="Enter your task">
        <button type="submit">Add Task</button>
    </form>

    <h2>Tasks</h2>

    <ul>
        <li>
            Learn HTML
            <button type="button">Complete</button>
            <button type="button">Delete</button>
        </li>

        <li>
            Learn JavaScript
            <button type="button">Complete</button>
            <button type="button">Delete</button>
        </li>

        <li>
            Build a Todo App
            <button type="button">Complete</button>
            <button type="button">Delete</button>
        </li>
    </ul>

</body>
</html>

```

**Important:** HTML alone can display the Todo App structure, but it cannot dynamically add, complete, or delete tasks. Those actions require JavaScript.