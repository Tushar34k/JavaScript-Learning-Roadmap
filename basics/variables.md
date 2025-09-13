# JavaScript Variables

Variables are used to store data values.

### `var`, `let`, and `const`

- `var`: Function-scoped, can be redeclared and updated.
- `let`: Block-scoped, can be updated but not redeclared.
- `const`: Block-scoped, cannot be updated or redeclared.

### Example

```javascript
// var
var a = 10;
a = 20;
var a = 30;
console.log(a); // 30

// let
let b = 10;
b = 20;
// let b = 30; // Error

// const
const c = 50;
// c = 60; // Error
```

### Notes
Always use `let` and `const` instead of `var` in modern JavaScript.
