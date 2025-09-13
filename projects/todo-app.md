# Todo App Example

A simple todo app using JavaScript and DOM.

### Features

- Add tasks
- Remove tasks
- Mark tasks as completed

### Example Code

```javascript
const form = document.getElementById('form');
const input = document.getElementById('input');
const list = document.getElementById('list');

form.addEventListener('submit', (e) => {
    e.preventDefault();
    const task = input.value.trim();
    if(task) {
        const li = document.createElement('li');
        li.textContent = task;
        list.appendChild(li);
        input.value = '';
    }
});
```
