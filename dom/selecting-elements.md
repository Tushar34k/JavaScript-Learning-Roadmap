# Selecting DOM Elements

You can access elements using different methods.

### Example

```javascript
// Select by ID
const title = document.getElementById("title");

// Select by class
const items = document.getElementsByClassName("item");

// Select by query selector
const firstItem = document.querySelector(".item");

// Select all items
const allItems = document.querySelectorAll(".item");

console.log(title);
console.log(items);
console.log(firstItem);
console.log(allItems);
```
