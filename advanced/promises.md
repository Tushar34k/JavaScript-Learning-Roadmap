# Promises in JavaScript

Promises handle asynchronous operations.

### Example

```javascript
const promise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        resolve("Promise resolved!");
    } else {
        reject("Promise rejected!");
    }
});

promise
    .then(result => console.log(result))
    .catch(error => console.error(error));
```
