# Modules in JavaScript

Modules allow you to split code into reusable pieces.

### Example (ES6 Module)

```javascript
// utils.js
export function add(a, b) {
    return a + b;
}

// main.js
import { add } from './utils.js';
console.log(add(5, 3));
```
