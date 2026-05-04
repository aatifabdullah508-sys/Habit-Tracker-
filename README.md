<!DOCTYPE html>
<html>
<head>
  <title>Habit Tracker</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: white;
      text-align: center;
      padding: 20px;
    }

    h1 {
      margin-bottom: 10px;
    }

    input {
      padding: 10px;
      width: 70%;
      border-radius: 10px;
      border: none;
      outline: none;
    }

    button {
      padding: 10px 15px;
      border: none;
      border-radius: 10px;
      background: #22c55e;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }

    .habit {
      background: #1e293b;
      margin: 10px auto;
      padding: 15px;
      border-radius: 15px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      width: 90%;
    }

    .done {
      text-decoration: line-through;
      opacity: 0.6;
    }

    .delete {
      background: red;
      margin-left: 10px;
    }
  </style>
</head>

<body>

  <h1>🔥 Habit Tracker</h1>
  <p>Stay consistent. Build your future.</p>

  <input type="text" id="habitInput" placeholder="Enter a habit...">
  <button onclick="addHabit()">Add</button>

  <div id="habitList"></div>

  <script>
    let habits = JSON.parse(localStorage.getItem("habits")) || [];

    function renderHabits() {
      let list = document.getElementById("habitList");
      list.innerHTML = "";

      habits.forEach((habit, index) => {
        let div = document.createElement("div");
        div.className = "habit";

        let text = document.createElement("span");
        text.innerText = habit.name;
        if (habit.done) text.classList.add("done");

        let doneBtn = document.createElement("button");
        doneBtn.innerText = "✔";
        doneBtn.onclick = () => toggleHabit(index);

        let deleteBtn = document.createElement("button");
        deleteBtn.innerText = "❌";
        deleteBtn.className = "delete";
        deleteBtn.onclick = () => deleteHabit(index);

        div.appendChild(text);
        div.appendChild(doneBtn);
        div.appendChild(deleteBtn);

        list.appendChild(div);
      });

      localStorage.setItem("habits", JSON.stringify(habits));
    }

    function addHabit() {
      let input = document.getElementById("habitInput");
      if (input.value.trim() === "") return;

      habits.push({ name: input.value, done: false });
      input.value = "";
      renderHabits();
    }

    function toggleHabit(index) {
      habits[index].done = !habits[index].done;
      renderHabits();
    }

    function deleteHabit(index) {
      habits.splice(index, 1);
      renderHabits();
    }

    renderHabits();
  </script>

</body>
</html>
