Here is your Todo App with **minimal CSS**, keeping it clean and beginner-friendly. No JavaScript yet.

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

        input {
            padding: 8px;
        }

        button {
            padding: 8px;
            cursor: pointer;
        }

        li {
            margin: 12px 0;
        }

        h1 {
            text-align: center;
        }
    </style>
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
            Learn CSS
            <button type="button">Complete</button>
            <button type="button">Delete</button>
        </li>

        <li>
            Learn JavaScript
            <button type="button">Complete</button>
            <button type="button">Delete</button>
        </li>
    </ul>

</body>
</html>

```

**What you learned:**

- `font-family` – changes font.
- `max-width` – limits content width.
- `margin: auto` – centers content horizontally.
- `padding` – adds inner spacing.
- `cursor: pointer` – changes cursor on hover.

Next step: Add JavaScript to make Add, Complete and Delete buttons functional.