// Ensure JavaScript runs after the DOM is fully loaded
document.addEventListener('DOMContentLoaded', () => {
    // Select DOM Elements
    const taskInput = document.getElementById('task-input');
    const addTaskBtn = document.getElementById('add-task-btn');
    const taskList = document.getElementById('task-list');

    // Array to hold our tasks, mirroring what's in Local Storage
    let tasks = []; // Initialize an empty array for tasks

    /**
     * @function saveTasksToLocalStorage
     * @description Saves the current tasks array to Local Storage.
     */
    function saveTasksToLocalStorage() {
        localStorage.setItem('tasks', JSON.stringify(tasks));
    }

    /**
     * @function addTask
     * @description Adds a new task to the To-Do list (DOM and Local Storage).
     * @param {string} taskTextParam - The text of the task to add.
     * @param {boolean} saveToStorage - Optional: Determines if the task should be saved to Local Storage (default: true).
     */
    function addTask(taskTextParam, saveToStorage = true) {
        // Retrieve and trim the value from the task input field.
        // If taskTextParam is provided (e.g., when loading from Local Storage), use it.
        // Otherwise, get it from the input field.
        const taskText = taskTextParam.trim(); // Ensure no leading/trailing spaces for consistency

        // Check if taskText is not empty
        if (taskText === "") {
            // Only alert if the task is being added via user input, not when loading from storage
            if (saveToStorage) {
                alert("Please enter a task!");
            }
            return; // Stop the function if input is empty
        }

        // Create a new li element for the task
        const listItem = document.createElement('li');
        listItem.textContent = taskText; // Set its textContent to taskText

        // Create a new button element for removing the task
        const removeButton = document.createElement('button');
        removeButton.textContent = "Remove";
        removeButton.className = 'remove-btn'; // Give it a class name of 'remove-btn'

        // Assign an onclick event to the remove button
        removeButton.onclick = () => {
            taskList.removeChild(listItem); // Remove from DOM

            // Update Task Removal with Local Storage Update:
            // Remove it from the tasks array in JavaScript
            tasks = tasks.filter(task => task !== taskText); // Remove the exact task text
            saveTasksToLocalStorage(); // Save updated array to Local Storage
        };

        // Append the remove button to the li element
        listItem.appendChild(removeButton);
        // Append the li to taskList
        taskList.appendChild(listItem);

        // Update Task Addition Functionality:
        // Also save tasks to Local Storage whenever a new task is added.
        if (saveToStorage) {
            tasks.push(taskText); // Add to our JavaScript array
            saveTasksToLocalStorage(); // Save the updated array to Local Storage
        }

        // Clear the task input field only if it was a new user input
        if (saveToStorage) {
            taskInput.value = '';
        }
    }

    /**
     * @function loadTasks
     * @description Loads tasks from Local Storage and displays them on the page.
     */
    function loadTasks() {
        // Initialize and Load Tasks:
        // Check Local Storage for an existing list of tasks.
        // Use localStorage.getItem('tasks') to retrieve the task list.
        // If tasks are found, parse them from JSON to an array.
        const storedTasks = JSON.parse(localStorage.getItem('tasks') || '[]');
        
        // Populate the local 'tasks' array with stored tasks
        tasks = storedTasks; 

        // For each stored task, call addTask (but don't save again to Local Storage)
        tasks.forEach(taskText => addTask(taskText, false)); // 'false' indicates not to save again to Local Storage
    }


    // Attach Event Listeners:
    // Add an event listener to addTaskBtn that calls addTask when clicked.
    // The input field's value is used by passing it directly.
    addTaskBtn.addEventListener('click', () => {
        // Only proceed if there's actual input
        if (taskInput.value.trim() !== '') {
            addTask(taskInput.value, true);
        } else {
            alert("Please enter a task!");
        }
    });

    // Add an event listener to taskInput for the 'keypress' event
    taskInput.addEventListener('keypress', (event) => {
        // Check if event.key is equal to 'Enter' before calling addTask
        if (event.key === 'Enter') {
            // Only proceed if there's actual input
            if (taskInput.value.trim() !== '') {
                addTask(taskInput.value, true);
            } else {
                alert("Please enter a task!");
            }
        }
    });

    // Invoke Load Function:
    // Call loadTasks when the DOM content is fully loaded
    loadTasks();
});
