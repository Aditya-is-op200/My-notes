The local storage doesnt update the tasks that are already there , it actually updates the whole local storage once at a time , so actually the whole array is going up there and it actually rewrites the whole thing. 

// To read from local storage 
What we want to do is that as soon as the page loads i want to read from the local storage grab all the tasks , store all the tasks inside this array and immediately after that i would like to run a loop and in that loop i will read all the individual tasks from the array and i would love to call this method `render tasks` on each of this tasks so it can go ahead and render it . 

So how it happens is that i need to put a eventListener on the whole document because i want my task to be done as soon as the page loads up .
BUT all these things have a potential failure as well because maybe there is a issue , server delay or something , we are trying to get a button here that is add tasks and we expect that it is already there but maybe it is not there so in that case this piece of code given below will not work because the DOM wasn't added properly , so it is a good idea to put it inside 
`document.addEventListener("DOMContentLoaded", () =>{})` 

The piece of code that was being reffered to is ->
```
  const todoInput = document.getElementById("todo-input");

  const addTaskButton = document.getElementById("add-task-btn");

  const todoList = document.getElementById("todo-list");
```


# Project Weather API

