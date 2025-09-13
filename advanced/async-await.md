# Async / Await

Async/Await makes handling promises easier.

### Example

```javascript
function fetchData() {
    return new Promise((resolve) => {
        setTimeout(() => resolve("Data loaded!"), 2000);
    });
}

async function loadData() {
    const data = await fetchData();
    console.log(data);
}

loadData();
```
