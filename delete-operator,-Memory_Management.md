 * [What is the purpose of the delete operator in Javascript?](https://stackoverflow.com/q/8945276/5081877)
 * [Memory release from local variable in JavaScript](https://stackoverflow.com/a/2681701/5081877)

----

#### [delete operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/delete)

The delete operator removes a given property from an object. On successful deletion, it will return true, else false will be returned. However, it is important to consider the following scenarios:

```javascript
console.log('Accessing Not defined vaiable : ', yash);
// Uncaught ReferenceError: yash is not defined

---------------------------------------------------------------------------------------

var a = 10; // allocates memory for a number
console.log('Variables declared with var, Initialized with some value [a = ', a, ']');
delete a; // No use
console.log('[a = ', a, ']');

---------------------------------------------------------------------------------------

y = 30;
console.log('with out declaring Variable, initializing value y = ', y, ']');
delete y; // Removed from memory
//console.log('ReferenceError: y is not defined [y  = ', y, ']');

---------------------------------------------------------------------------------------

var obj = {
  a: 1,
  b: null
}; // allocates memory for an object and contained values

console.log('Object with value [ obj = ', obj, ']'); // obj =  {a: 1, b: null}
delete obj['a'];

console.log('Object with value [ obj = ', obj, ']'); // obj =  {b: null}

---------------------------------------------------------------------------------------

var arr = [1, null, 'yash']; // allocates memory for the array and contained values
console.log('Array Object with values [ arr = ', arr, ']');
// arr =  (3) [1, null, "yash"] ] {0:1, 1:null, 2:"yash" « length:3 }

// Run later for next hoisting process.
delete arr[2] // value empty, but the array element still exists
console.log('Array Object with values [ arr = ', arr, ']');
// arr =  (3) [1, null, empty], {0:1, 1:null « length:3 }

arr.push('new');
// arr =  (4) [1, null, empty, 'new'], {0:1, 1:null, 3:"new" « length:4 }

delete arr; // No use
arr.pop();
```

----

#### [Memory_Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)

Regardless of the programming language, memory life cycle is pretty much always the same:

 * Allocate the memory you need
 * Use the allocated memory (read, write)
 * Release the allocated memory when it is not needed anymore