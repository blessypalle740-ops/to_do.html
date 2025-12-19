# to_do.html<!DOCTYPE html>
<html>
<head>
    <title>Simple To_Do List</title>

    <style>
            body {
                font-family: Arial, sans-serif;
                background: #444;
                text-align: center;;
            }

            .container {
                background: skyblue;
                width: 300px;
                margin: 50px auto;
                padding: 20px;
                border-radius: 5px;
            }

            input {
                width: 70%;
                padding: 5px;
            }

            button {
                padding: 5px 10px;
                cursor: pointer;
            }

            u1 {
                list-style: none;
                padding: 0;
            }

            li {
                background: #bbb;
                margin: 5px 0;
                padding: 5px;
            }

            .delete {
                float: right;
                color: aquamarine;
                cursor: pointer;
            }
            </style>
            </head>

            <body>

                <div class="container">
                    <h2>To-Do List</h2>

                    <input type="text" id="taskInput" placeholder="Enter task">
                    <button onclick="addTask()">Add</button>

                    <u1 id="taskList"></u1>
                    </div>

                    <script>
                        function addTask() {
                            var task = document.getElementById("taskInput").value;
                        

                        if (task == "") {
                            alert("Please enter a task");
                            return;
                        }

                        var li = document.createElement("li");
                        li.innerHTML = task + "<span class='delete' onclick='removeTask(this)'>X</span>";
                        
                        document.getElementById("taskList").appendChild(li);
                        document.getElementById("taskInput").value = "";
                    }

                    function removeTask(element) {
                        element.parentElement.remove();
                    }
                    </script>
            </body>
        </html>  
