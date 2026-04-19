# 🧠 JS + DSA Complete Interview Master Guide
> **For**: Software Engineers targeting Product Companies (SDE-2 level)
> **Language**: JavaScript (for DSA) — the right choice if JS is your strongest language
> **Covers**: JS Fundamentals → DSA Topics → LeetCode Problems → Company-wise Asked Questions

---

## 📌 TABLE OF CONTENTS
1. [JS Fundamentals for DSA](#part-1-javascript-fundamentals-for-dsa)
2. [DSA Topics + Patterns + LeetCode Problems](#part-2-dsa-topics-patterns--leetcode-problems)
3. [Company-wise Frequently Asked LeetCode](#part-3-company-wise-frequently-asked-leetcode)

---

# PART 1: JavaScript Fundamentals for DSA

> Master these first. Bad JS knowledge = bugs in interviews even if you know the algorithm.

---

## 1️⃣ Variables & Types

### 📖 Theory
JavaScript is a **dynamically typed** language — variables don't have a fixed type, the value does. This means the same variable can hold a number, then a string, then an object. In DSA, this flexibility is useful but also dangerous: type coercion bugs are silent killers in interviews. Always use `const` for values that won't be reassigned and `let` for everything else. Never use `var` — it has function scope (not block scope) which causes bugs inside loops and conditionals.

### 🌍 Real-Life Analogy
Think of `var` like a sticky note on your desk — anyone in the office (any function) can read it. `let` is like a note locked inside a meeting room — only visible inside that room (block). `const` is like a laminated card — the card itself can't be replaced, but if it has a list written on it, you can still edit items on the list (like pushing to a const array).

```js
// Always use let / const in DSA — never var (scoping bugs)
let x = 5;
const arr = [1, 2, 3]; // const doesn't mean immutable for arrays/objects

// Type checks (important for edge cases)
typeof null        // "object" ← famous JS gotcha
typeof undefined   // "undefined"
typeof NaN         // "number" ← another gotcha
Number.isInteger(4.0)  // true
Number.isFinite(Infinity) // false
Number.isNaN(NaN)  // true (safer than isNaN())

// Infinity — used in DSA for comparisons
let min = Infinity;
let max = -Infinity;

// Integer limits — important for overflow awareness
Number.MAX_SAFE_INTEGER  // 9007199254740991 (2^53 - 1)
Number.MIN_SAFE_INTEGER  // -9007199254740991
// JS doesn't overflow like Java/C++ — but be aware of precision loss
```

### 🎯 Interview Questions
> 1. **What is the difference between `null` and `undefined` in JavaScript?**
>    - `undefined` = declared but not assigned. `null` = intentionally set to "no value". `typeof null === "object"` is a historical JS bug.
> 2. **Why does `typeof NaN === "number"` ?**
>    - NaN stands for "Not a Number" but it IS of the number type — it's an invalid number result (e.g., `0/0`, `parseInt("abc")`).
> 3. **What is `Number.MAX_SAFE_INTEGER` and why does it matter?**
>    - JS uses 64-bit floating point (IEEE 754). Beyond 2^53-1, integer precision is lost. Use `BigInt` for very large numbers.
> 4. **When would you use `Number.isNaN()` over `isNaN()`?**
>    - `isNaN("hello")` returns `true` (coerces to number first). `Number.isNaN("hello")` returns `false`. Always prefer `Number.isNaN()` in DSA.

---

## 2️⃣ Arrays — The Most Used Data Structure in DSA

### 📖 Theory
An array is a **contiguous block of memory** storing elements of the same logical type, indexed from 0. In JS, arrays are dynamic (auto-resize), can hold mixed types, and are objects under the hood. They're the foundation of most DSA problems — almost every pattern (sliding window, two pointers, prefix sum) uses arrays. The key to mastering arrays is knowing which operations are O(1) vs O(n), especially that `shift()` and `unshift()` are O(n) because they re-index every element.

### 🌍 Real-Life Analogy
Think of an array like **reserved seats in a cinema row** — each seat has a fixed number (index), you can jump directly to seat 5 (O(1) access), but if you add a seat at the front, everyone has to shift one seat to the right (O(n) for `unshift`). Adding a seat at the end is easy because the row just extends (O(1) for `push`).

```js
// --- CREATION ---
const arr = new Array(5).fill(0);        // [0, 0, 0, 0, 0]
const grid = Array.from({length:3}, () => new Array(3).fill(0)); // 2D array

// --- MUTATING (modify original) ---
arr.push(val);          // O(1) — add to end
arr.pop();              // O(1) — remove from end
arr.unshift(val);       // O(n) — add to front ← AVOID in tight loops
arr.shift();            // O(n) — remove from front ← AVOID in tight loops
arr.splice(i, count);   // O(n) — remove/insert at index

// --- NON-MUTATING (return new) ---
arr.slice(start, end);      // O(k) — subarray [start, end)
arr.concat(arr2);           // O(n+m) — merge arrays
arr.flat();                 // flatten nested arrays
arr.flatMap(fn);            // map + flat in one step

// --- SEARCH ---
arr.indexOf(val);           // O(n) — first index or -1
arr.lastIndexOf(val);       // O(n) — last index or -1
arr.includes(val);          // O(n) — boolean
arr.find(fn);               // O(n) — first element matching condition
arr.findIndex(fn);          // O(n) — first index matching condition

// --- ITERATION ---
arr.forEach(fn);            // no return value — just iterate
arr.map(fn);                // returns new array
arr.filter(fn);             // returns filtered new array
arr.reduce((acc, cur) => acc + cur, 0);  // accumulate to single value
arr.every(fn);              // true if ALL pass
arr.some(fn);               // true if ANY passes

// --- SORTING (critical for DSA — default is lexicographic!) ---
[10, 9, 2].sort();              // ❌ wrong: [10, 2, 9] (string sort)
[10, 9, 2].sort((a,b) => a-b); // ✅ ascending:  [2, 9, 10]
[10, 9, 2].sort((a,b) => b-a); // ✅ descending: [10, 9, 2]

// Custom sort for objects
people.sort((a, b) => a.age - b.age);

// --- DESTRUCTURING ---
const [first, second, ...rest] = arr;
const [a, , b] = [1, 2, 3]; // skip elements — a=1, b=3

// --- SPREAD ---
const copy = [...arr];          // shallow copy
const merged = [...arr1, ...arr2];
Math.max(...arr);               // spread into Math.max
```

### 🎯 Interview Questions
> 1. **What is the difference between `arr.map()` and `arr.forEach()`?**
>    - `map()` returns a new array. `forEach()` returns `undefined`. Use `map` when you need a transformed array, `forEach` for side effects only.
> 2. **Why should you avoid `arr.shift()` inside a loop?**
>    - `shift()` is O(n) because it removes the first element and re-indexes every remaining element. In a loop of n iterations, total complexity becomes O(n²). Use a pointer variable (`let head = 0`) instead.
> 3. **What does `arr.sort()` do by default and why is it dangerous in DSA?**
>    - Default sort converts elements to strings and sorts lexicographically. So `[10,9,2].sort()` gives `[10,2,9]`. Always pass a comparator: `(a,b) => a-b`.
> 4. **What is the difference between `arr.slice()` and `arr.splice()`?**
>    - `slice(start, end)` is non-mutating — returns a shallow copy. `splice(start, deleteCount)` mutates the original array.
> 5. **How would you flatten a deeply nested array in one line?**
>    - `arr.flat(Infinity)` — the argument is the depth. `Infinity` flattens all levels.

---

## 3️⃣ Strings — Immutable in JS

### 📖 Theory
In JavaScript, strings are **primitive values and immutable** — you cannot change a character in place like you would in C++. Every string method (like `replace`, `toUpperCase`, `slice`) returns a **brand new string**. This matters in DSA because repeated string concatenation inside loops (`str += char`) is O(n²) — each `+` creates a new string and copies all previous characters. The correct pattern is to push to an array and `.join('')` at the end, which is O(n).

### 🌍 Real-Life Analogy
Think of a string like a **printed newspaper** — you can read any word instantly (O(1) index access), but you can't change a word in place. If you want a corrected version, you have to reprint the whole thing (create a new string). That's why string operations always return a new string rather than modifying the original.

```js
// Strings are IMMUTABLE — all methods return new strings
const s = "hello world";

// --- BASICS ---
s.length;                   // 11
s[0];                       // 'h'  (read only — can't assign)
s.charAt(0);                // 'h'
s.charCodeAt(0);            // 104 (ASCII code)
String.fromCharCode(104);   // 'h'

// --- SEARCH ---
s.indexOf('o');             // 4
s.lastIndexOf('o');         // 7
s.includes('world');        // true
s.startsWith('hello');      // true
s.endsWith('world');        // true

// --- TRANSFORM ---
s.toUpperCase();            // "HELLO WORLD"
s.toLowerCase();            // "hello world"
s.trim();                   // remove leading/trailing whitespace
s.trimStart();
s.trimEnd();
s.replace('hello', 'hi');   // replaces FIRST match
s.replaceAll('l', 'L');     // replaces ALL matches

// --- SPLIT / JOIN (critical for DSA) ---
s.split(' ');               // ["hello", "world"]
s.split('');                // ["h","e","l","l","o"," ","w","o","r","l","d"]
['a','b','c'].join('');     // "abc"
['a','b','c'].join('-');    // "a-b-c"

// --- SLICE / SUBSTRING ---
s.slice(0, 5);              // "hello"   (supports negative index)
s.slice(-5);                // "world"
s.substring(0, 5);          // "hello"   (no negative index support)

// --- REPEAT / PAD ---
'ab'.repeat(3);             // "ababab"
'5'.padStart(3, '0');       // "005"
'5'.padEnd(3, '0');         // "500"

// --- DSA PATTERNS ---
// Convert string to array for manipulation
const arr = s.split('');
arr[0] = 'H';
const result = arr.join('');

// Check lowercase letter
const isLower = c >= 'a' && c <= 'z';

// Convert char to index (a=0, b=1...)
const idx = s.charCodeAt(i) - 'a'.charCodeAt(0);

// Frequency count — most common DSA pattern
const freq = new Array(26).fill(0);
for (const c of s) freq[c.charCodeAt(0) - 97]++;

// Template literals (useful for building strings)
const msg = `Value is ${x}`;
```

### 🎯 Interview Questions
> 1. **Why is string concatenation in a loop O(n²) and how do you fix it?**
>    - Each `str += char` creates a new string and copies all previous characters. Fix: push chars to an array and `join('')` at the end — O(n) total.
> 2. **How do you reverse a string in JavaScript?**
>    - `s.split('').reverse().join('')`. Strings are immutable, so you must convert to array first.
> 3. **What is the difference between `s.slice()` and `s.substring()`?**
>    - `slice()` supports negative indices (`s.slice(-3)` = last 3 chars). `substring()` treats negatives as 0 and swaps if start > end.
> 4. **How would you check if two strings are anagrams of each other?**
>    - Build frequency count for both strings (using an array of 26 or a Map), then compare. Time: O(n), Space: O(1) since alphabet is fixed.
> 5. **How do you convert a character to its alphabetical index (a=0, b=1...)?**
>    - `c.charCodeAt(0) - 97` where 97 is ASCII for 'a'. This is used in frequency arrays: `freq[c.charCodeAt(0) - 97]++`.

---

## 4️⃣ Map & Set — Must Know for O(1) Lookups

### 📖 Theory
A **Map** is a key-value data structure that provides O(1) average time for `get`, `set`, `has`, and `delete`. Unlike plain objects, Map keys can be **any type** (objects, arrays, numbers) and the Map maintains **insertion order**. A **Set** is a collection of unique values with O(1) add, has, and delete. Both are backed by hash tables internally. In DSA, Map replaces the need for manual frequency counters and Set eliminates duplicates or provides O(1) "have I seen this?" lookups.

### 🌍 Real-Life Analogy
Think of a **Map** like a hotel reception desk with a key rack — each room number (key) maps to a guest name (value). You can instantly find who's in room 305 (O(1) lookup). A **Set** is like a **guest list at the hotel entrance** — it only stores each name once, and the bouncer checks in O(1) whether a guest is on the list or not.

```js
// --- MAP (key-value, any key type, maintains insertion order) ---
const map = new Map();
map.set('key', 'value');
map.set(42, 'number key');       // keys can be any type (unlike plain objects)
map.get('key');                  // 'value'
map.has('key');                  // true
map.delete('key');
map.size;                        // number of entries
map.clear();

// Iterate map
for (const [key, val] of map) { ... }
map.forEach((val, key) => { ... });

// Initialize with entries
const map2 = new Map([['a', 1], ['b', 2]]);

// Use plain object as frequency map (faster for string keys)
const freq = {};
for (const c of str) {
  freq[c] = (freq[c] || 0) + 1;
}
// OR with Map:
for (const c of str) {
  map.set(c, (map.get(c) || 0) + 1);
}

// --- SET (unique values, O(1) add/has/delete) ---
const set = new Set();
set.add(1); set.add(2); set.add(1); // {1, 2}
set.has(1);       // true
set.delete(1);
set.size;         // number of elements

// Convert array to set to remove duplicates
const unique = [...new Set(arr)];

// Set operations (no built-in — implement manually)
const union        = new Set([...setA, ...setB]);
const intersection = new Set([...setA].filter(x => setB.has(x)));
const difference   = new Set([...setA].filter(x => !setB.has(x)));

// Iterate set
for (const val of set) { ... }
```

### 🎯 Interview Questions
> 1. **When should you use a Map vs a plain object `{}` for a frequency counter?**
>    - Use a plain object `{}` for string/number keys (faster in V8). Use `Map` when keys are non-primitive types (objects, arrays) or when insertion order matters.
> 2. **What is the time complexity of `Map.get()` and `Map.set()`?**
>    - O(1) average case (hash table). O(n) worst case due to hash collisions, but extremely rare in practice.
> 3. **How would you find all duplicate elements in an array using a Set?**
>    - Iterate the array. For each element, if it's already in the Set → it's a duplicate. Else, add it to the Set. Time: O(n), Space: O(n).
> 4. **What is the difference between `Map` and `WeakMap`?**
>    - `WeakMap` keys must be objects and are held weakly (allow garbage collection). `WeakMap` has no `.size`, no iteration. Use `Map` in DSA always — `WeakMap` is for memory-sensitive production code.
> 5. **How do you count character frequencies using a Map in JS?**
>    - `map.set(c, (map.get(c) ?? 0) + 1)` inside a for..of loop. `?? 0` handles first occurrence safely.

---

## 5️⃣ Math Methods — Used Constantly in DSA

### 📖 Theory
JavaScript's `Math` object provides a collection of static methods for numerical operations. All methods are O(1). The most important DSA gotcha is that **JS has no integer division operator** — dividing two numbers always returns a float. You must use `Math.floor(a / b)` for floor division. Also, the **modulo operator `%` can return negative values** for negative dividends (unlike Python's always-positive modulo), which causes bugs in cyclic array problems.

### 🌍 Real-Life Analogy
Think of `Math.floor` like the **floor button in an elevator** — if you press 3.7, it takes you to floor 3 (rounds down always). `Math.ceil` takes you to floor 4. `Math.round` uses standard rounding. This matters in binary search: `Math.floor((l + r) / 2)` ensures your midpoint is always a valid integer index, not 4.5.

```js
Math.max(a, b);          // maximum of two values
Math.min(a, b);          // minimum of two values
Math.max(...arr);        // max of array (spread)
Math.abs(x);             // absolute value
Math.floor(x);           // round down → 3.9 → 3
Math.ceil(x);            // round up  → 3.1 → 4
Math.round(x);           // round nearest
Math.sqrt(x);            // square root
Math.pow(x, n);          // x^n (also use x**n)
Math.log(x);             // natural log
Math.log2(x);            // log base 2
Math.trunc(x);           // truncate decimal → -3.7 → -3

// Integer division (JS has no int type)
const div = Math.floor(a / b);   // floor division
const div2 = (a / b) | 0;        // bitwise trick for positive numbers only

// Modulo (watch out with negatives!)
(-7) % 3   // -1 in JS (not 2 like Python)
(((-7) % 3) + 3) % 3   // ✅ always positive modulo

// Random integer in range [min, max]
Math.floor(Math.random() * (max - min + 1)) + min;
```

### 🎯 Interview Questions
> 1. **What is the result of `(-7) % 3` in JavaScript? How do you get the mathematical modulo?**
>    - Result is `-1`. Mathematical modulo (always positive): `((n % m) + m) % m`. This is critical for circular array problems.
> 2. **What is the difference between `Math.floor()`, `Math.ceil()`, and `Math.trunc()`?**
>    - `floor(-3.2) = -4` (toward -Infinity). `ceil(-3.2) = -3` (toward +Infinity). `trunc(-3.2) = -3` (toward 0, chops decimal). In DSA, always use `floor` for midpoint calculation.
> 3. **Why can't you do `Math.max(arr)` directly?**
>    - `Math.max()` accepts individual arguments, not an array. Use spread: `Math.max(...arr)`. But for large arrays (n > 10^5), spread can cause a stack overflow — use `arr.reduce((a,b) => Math.max(a,b))` instead.
> 4. **How would you implement integer square root without using `Math.sqrt()`?**
>    - Binary search on the answer: search between 0 and n for the largest x where `x*x <= n`. O(log n) — LC #69 (Sqrt(x)).

---

## 6️⃣ Recursion & the Call Stack

### 📖 Theory
Recursion is a function that **calls itself** with a smaller input until it reaches a base case. Every recursive call is pushed onto the **call stack** — a LIFO data structure maintained by the JS engine. When the base case is hit, the stack unwinds and returns propagate back up. JS's default call stack depth is ~10,000–15,000 frames. For larger inputs, deep recursion causes a **"Maximum call stack size exceeded"** error (stack overflow). In such cases, convert recursion to iterative using an explicit stack. Memoization (caching results) converts naive O(2^n) recursion to O(n) by avoiding recomputation.

### 🌍 Real-Life Analogy
Think of recursion like **Russian nesting dolls (Matryoshka)**. To find the smallest doll inside, you open the outermost doll, then call the same "open" operation on the inner doll, and so on. The base case is when you reach a doll that doesn't open anymore. Each opened doll stays on your table (the call stack) until you're done. If the dolls are infinitely nested with no base case, your table overflows — that's a stack overflow.

```js
// Every recursive function needs:
// 1. Base case (stop condition)
// 2. Recursive case (progress toward base)
// 3. Return value

function factorial(n) {
  if (n <= 1) return 1;           // base case
  return n * factorial(n - 1);    // recursive case
}

// --- MEMOIZATION PATTERN (top-down DP) ---
function fib(n, memo = {}) {
  if (n in memo) return memo[n];
  if (n <= 1) return n;
  return memo[n] = fib(n-1, memo) + fib(n-2, memo);
}

// --- TAIL RECURSION (JS engines may or may not optimize) ---
// Convert to iterative if stack overflow is a concern (n > 10^4)

// JS default call stack limit ~ 10,000-15,000 frames
// For deep recursion → convert to iterative with explicit stack
function dfsIterative(root) {
  const stack = [root];
  while (stack.length) {
    const node = stack.pop();
    if (!node) continue;
    // process node
    stack.push(node.right);
    stack.push(node.left);
  }
}
```

### 🎯 Interview Questions
> 1. **What are the three pillars of a correct recursive function?**
>    - (1) Base case — when to stop. (2) Recursive call with a strictly smaller input. (3) Return value — how to combine results from sub-problems.
> 2. **What is memoization and how is it different from tabulation?**
>    - Memoization = top-down DP: recursive + cache results in a Map/object. Tabulation = bottom-up DP: iterative, fill a table from base case up. Both give same time complexity; tabulation avoids stack overhead.
> 3. **What causes a "Maximum call stack size exceeded" error and how do you fix it?**
>    - Stack overflow from too many nested recursive calls (typically n > 10,000 in JS). Fix: convert to iterative using an explicit array as a stack, or use tail recursion if the engine supports it.
> 4. **How does the time complexity change from O(2^n) to O(n) in Fibonacci with memoization?**
>    - Without memo: each call branches into 2 more calls, total nodes = 2^n. With memo: each unique n is computed once and cached, so only n unique states are computed = O(n) time, O(n) space.

---

## 7️⃣ Bitwise Operators — For Bit Manipulation Problems

### 📖 Theory
Bitwise operators work on the **binary representation of integers** at the hardware level, making them extremely fast (single CPU instruction). In JS, all bitwise operations convert the operand to a **32-bit signed integer** first, then apply the operation, then return a standard JS number. The most important DSA trick is **XOR** (`^`): `n ^ n = 0` and `n ^ 0 = n`. This means XOR-ing a list of numbers where every number appears twice except one will leave you with the unique one. This is the core of LC #136 (Single Number).

### 🌍 Real-Life Analogy
Think of an integer like a **row of light switches** (bits), each either ON (1) or OFF (0). AND (`&`) turns a switch ON only if **both** original switches were ON. OR (`|`) turns it ON if **either** was ON. XOR (`^`) turns it ON only if the switches were **different**. Left shift (`<<`) is like **doubling the value** by sliding all switches one position left (a new 0 enters on the right). Right shift (`>>`) is **halving** — sliding everything right.

```js
// AND  &    →  both bits must be 1
// OR   |    →  at least one bit is 1
// XOR  ^    →  bits must be different (key: n ^ n = 0, n ^ 0 = n)
// NOT  ~    →  flip all bits (~n = -(n+1))
// Left shift  <<   →  multiply by 2^k
// Right shift >>   →  divide by 2^k (signed)
// Zero-fill  >>>  →  unsigned right shift

// --- Common DSA tricks ---
n & 1          // check if odd (1) or even (0)
n >> 1         // same as Math.floor(n/2)
n << 1         // same as n*2
n & (n-1)      // removes lowest set bit (check power of 2: n&(n-1)===0)
n & (-n)       // isolates lowest set bit
x ^ x          // 0  ← used to find single number
x ^ 0          // x

// Count set bits (Brian Kernighan)
function countBits(n) {
  let count = 0;
  while (n) { n &= n - 1; count++; }
  return count;
}

// Check if power of 2
const isPow2 = n > 0 && (n & (n-1)) === 0;
```

### 🎯 Interview Questions
> 1. **How do you check if a number is odd using bitwise operators?**
>    - `n & 1` — if result is 1, odd; if 0, even. Faster than `n % 2` (single CPU instruction vs division).
> 2. **Explain the XOR trick used in "Find the Single Number" (LC #136).**
>    - XOR every number together. Since `n ^ n = 0` and `n ^ 0 = n`, all paired numbers cancel out, leaving only the unique number. Time O(n), Space O(1).
> 3. **Why does `n & (n-1)` remove the lowest set bit?**
>    - Subtracting 1 flips the lowest set bit to 0 and all bits below it to 1. ANDing with the original then clears that bit. Used to count set bits (Brian Kernighan's algorithm).
> 4. **How would you multiply a number by 8 using only bit shifts?**
>    - `n << 3` (left shift by 3 = multiply by 2^3 = 8). Works for non-negative integers. Be careful: JS converts to 32-bit signed int for bitwise ops.

---

## 8️⃣ Linked List Node (Build from Scratch in Interviews)

### 📖 Theory
A linked list is a **linear data structure where each node stores a value and a pointer to the next node**. Unlike arrays, nodes are **not stored contiguously in memory** — they're scattered, connected only through pointers. This means O(n) access (you must traverse from the head), but O(1) insertion/deletion once you have a pointer to the location. In interviews, the most common pattern is the **dummy node** — a fake head node before the real list that eliminates edge case handling for head deletion. The second essential pattern is **fast/slow pointers** — two pointers moving at different speeds to detect cycles or find the middle node.

### 🌍 Real-Life Analogy
Think of a linked list like a **treasure hunt** — each clue (node) tells you the next location (next pointer), but you can't skip to clue 5 directly; you must follow the chain from the start. Arrays are like a **numbered locker room** — you can go directly to locker 5 (O(1) access). Linked lists sacrifice random access for flexible insertion/deletion.

```js
class ListNode {
  constructor(val = 0, next = null) {
    this.val = val;
    this.next = next;
  }
}

// Build a linked list from array
function buildList(arr) {
  const dummy = new ListNode(0);
  let cur = dummy;
  for (const val of arr) {
    cur.next = new ListNode(val);
    cur = cur.next;
  }
  return dummy.next;
}
```

### 🎯 Interview Questions
> 1. **Why do we use a dummy node in linked list problems?**
>    - The dummy node acts as a stable head before the real list. It eliminates special-casing when the actual head might be deleted or changed. After operations, return `dummy.next` as the new head.
> 2. **How do fast/slow pointers detect a cycle in a linked list (Floyd's Algorithm)?**
>    - Slow moves 1 step, fast moves 2 steps. If there's a cycle, fast eventually laps slow and they meet inside the cycle. If no cycle, fast reaches null. Time O(n), Space O(1) — much better than using a visited Set.
> 3. **How would you find the middle of a linked list in one pass?**
>    - Fast/slow pointer: when fast reaches the end (or null), slow is at the middle. This is the foundation for "Reorder List" (LC #143) and merge sort on linked lists.
> 4. **What is the time complexity of reversing a linked list iteratively vs recursively?**
>    - Both are O(n). Iterative uses O(1) extra space. Recursive uses O(n) space on the call stack (one frame per node). Prefer iterative in interviews unless asked for recursive.

---

## 9️⃣ Tree Node (Used in All Tree Problems)

### 📖 Theory
A **Binary Tree** is a hierarchical data structure where each node has at most two children (left and right). A **Binary Search Tree (BST)** adds the property: all values in the left subtree are smaller than the root, all in the right are greater. Trees are naturally recursive — every subtree is itself a tree. There are two traversal families: **DFS (Depth-First Search)** which goes deep before wide (preorder, inorder, postorder — all use the call stack), and **BFS (Breadth-First Search)** which goes level by level (uses a queue). Inorder traversal of a BST gives elements in sorted order — a crucial property for many BST problems.

### 🌍 Real-Life Analogy
Think of a binary tree like a **corporate org chart**. The CEO is the root. Each manager (node) has at most two direct reports (left/right children). DFS is like following one branch of command all the way down before backtracking — like doing a deep-dive into one department first. BFS is like visiting every person on the same level (all VPs first, then all directors, etc.) before going deeper.

```js
class TreeNode {
  constructor(val = 0, left = null, right = null) {
    this.val = val;
    this.left = left;
    this.right = right;
  }
}
```

### 🎯 Interview Questions
> 1. **What is the difference between DFS preorder, inorder, and postorder traversal?**
>    - Preorder: Root → Left → Right (used for copying/serializing trees). Inorder: Left → Root → Right (gives sorted order for BSTs). Postorder: Left → Right → Root (used for deletion, calculating subtree sizes).
> 2. **When would you use BFS over DFS on a binary tree?**
>    - BFS (level-order) when the answer depends on levels: shortest path, level averages, right side view. DFS when you need to explore a full path: max depth, path sum, leaf detection.
> 3. **How do you validate a Binary Search Tree?**
>    - DFS with min/max bounds. At each node, check `min < node.val < max`. Pass updated bounds down: left child gets `(min, node.val)`, right child gets `(node.val, max)`. LC #98.
> 4. **What is the height/depth of a binary tree and how do you calculate it?**
>    - Height = max number of edges from root to a leaf. `height(node) = 1 + max(height(left), height(right))`. Base case: `height(null) = 0` (or -1 depending on definition).

---

## 🔟 Queue & Stack Using Arrays

### 📖 Theory
A **Stack** is a LIFO (Last In, First Out) data structure — the last item pushed is the first one popped. Think of it as a pile. In JavaScript, arrays natively support stack operations with `push()` and `pop()` at O(1). A **Queue** is FIFO (First In, First Out) — items are processed in the order they arrive. JS arrays support `push()` for enqueue but `shift()` for dequeue is O(n) because it re-indexes the entire array. For true O(1) queues in interviews, use a pointer-based approach or a doubly linked list. Both Stack and Queue are the engines behind DFS (stack) and BFS (queue) graph traversals.

### 🌍 Real-Life Analogy
A **Stack** is like a **stack of plates** — you always take the top plate (last added). A **Queue** is like a **checkout line at a supermarket** — the first person who queued is the first to be served (FIFO). A **Deque (double-ended queue)** is like a **bus with doors at both ends** — people can board and exit from either end. This is used for the Sliding Window Maximum problem.

```js
// STACK (LIFO) — use array end
const stack = [];
stack.push(val);     // push  O(1)
stack.pop();         // pop   O(1)
stack[stack.length-1]; // peek O(1)

// QUEUE (FIFO) — DO NOT use shift() for large inputs (O(n))
// Use a pointer instead:
const queue = [];
let head = 0;
queue.push(val);          // enqueue O(1)
const front = queue[head++]; // dequeue O(1) with pointer

// Or use a proper deque (double-ended queue) for sliding window max:
const deque = [];           // stores indices
deque.push(i);              // add to back
deque.shift();              // remove from front (only OK for small n)
deque[0];                   // front peek
deque[deque.length-1];      // back peek
```

### 🎯 Interview Questions
> 1. **What is the difference between a Stack and a Queue? Give a DSA use case for each.**
>    - Stack (LIFO): DFS graph traversal, function call stack, valid parentheses, undo/redo. Queue (FIFO): BFS graph/tree traversal, level-order traversal, task scheduling.
> 2. **Why is using `arr.shift()` to dequeue a bottleneck and how do you solve it?**
>    - `shift()` is O(n) — removes element at index 0 and re-indexes all elements. Fix: use a `head` pointer and access `queue[head++]`. This makes dequeue O(1) at the cost of unused memory, which is acceptable in interviews.
> 3. **What is a Monotonic Stack and when would you use it?**
>    - A stack that maintains elements in strictly increasing or decreasing order. Used for "next greater element", "daily temperatures", "largest rectangle in histogram" problems. When a new element breaks the order, pop until the stack is valid — the popped elements' "answer" is the current element.
> 4. **Implement a queue using two stacks.**
>    - Use `stackIn` for enqueue (push to it). For dequeue, if `stackOut` is empty, move all elements from `stackIn` to `stackOut` (reverses order). Pop from `stackOut`. Amortized O(1) per operation. LC #232.

---

## 1️⃣1️⃣ Priority Queue / Min-Heap (JS has NO built-in — must implement)

### 📖 Theory
A **Heap** is a complete binary tree that satisfies the heap property: in a **MinHeap**, every parent is smaller than or equal to its children (root is always the minimum). In a **MaxHeap**, every parent is larger. Heaps are stored as arrays — for a node at index `i`, left child is at `2i+1`, right child at `2i+2`, parent at `Math.floor((i-1)/2)`. Insert is O(log n) — add to end and "bubble up". Delete-min is O(log n) — swap root with last, remove last, then "sink down". Peek (get min) is O(1). Heaps are the backbone of priority queues, Dijkstra's algorithm, and all "Top K" problems.

### 🌍 Real-Life Analogy
Think of a MinHeap like an **emergency room triage system**. Patients (tasks) are assigned priority numbers — lower number = higher urgency. When a doctor is free, they always call the patient with the lowest priority number first (O(1) peek). When a new patient arrives, they're placed appropriately without re-sorting everyone (O(log n) insert). This is exactly how OS schedulers and Dijkstra's shortest path work — always process the cheapest/shortest option next.

```js
// ⚠️ JS does NOT have a built-in heap/priority queue
// In interviews: either implement a MinHeap or use a sorted array trick

// --- MinHeap Implementation (must memorize) ---
class MinHeap {
  constructor() { this.heap = []; }

  push(val) {
    this.heap.push(val);
    this._bubbleUp(this.heap.length - 1);
  }

  pop() {
    const min = this.heap[0];
    const last = this.heap.pop();
    if (this.heap.length > 0) {
      this.heap[0] = last;
      this._sinkDown(0);
    }
    return min;
  }

  peek() { return this.heap[0]; }
  size() { return this.heap.length; }

  _bubbleUp(i) {
    while (i > 0) {
      const parent = Math.floor((i - 1) / 2);
      if (this.heap[parent] <= this.heap[i]) break;
      [this.heap[parent], this.heap[i]] = [this.heap[i], this.heap[parent]];
      i = parent;
    }
  }

  _sinkDown(i) {
    const n = this.heap.length;
    while (true) {
      let smallest = i;
      const l = 2*i+1, r = 2*i+2;
      if (l < n && this.heap[l] < this.heap[smallest]) smallest = l;
      if (r < n && this.heap[r] < this.heap[smallest]) smallest = r;
      if (smallest === i) break;
      [this.heap[smallest], this.heap[i]] = [this.heap[i], this.heap[smallest]];
      i = smallest;
    }
  }
}

// For MaxHeap: negate values on push/pop
// heap.push(-val);  val = -heap.pop();
```

### 🎯 Interview Questions
> 1. **Why doesn't JavaScript have a built-in Priority Queue and what is the workaround?**
>    - JS doesn't include heap/PQ in its standard library (unlike Java's `PriorityQueue`). Workaround: implement a MinHeap class (memorize the template), or for small n, sort the array after each insert. In real production code, use a library like `heap-js`.
> 2. **What is the time complexity of finding the Kth largest element using a MinHeap of size K?**
>    - Process all n elements: push to heap, if heap size > K pop the min. After n elements, the heap's root (minimum of the K largest) is the Kth largest. Time: O(n log K). Space: O(K). Better than sorting O(n log n) when K << n.
> 3. **How would you implement a MaxHeap using your MinHeap class?**
>    - Negate values on insert: `heap.push(-val)`. Negate again on pop: `const val = -heap.pop()`. This flips the ordering so the largest negative (= largest original) bubbles to the top.
> 4. **What is the relationship between index `i`, its left child, right child, and parent in a heap array?**
>    - Left child: `2*i + 1`. Right child: `2*i + 2`. Parent: `Math.floor((i-1) / 2)`. Root is at index 0.

---

## 1️⃣2️⃣ Graph Representation

### 📖 Theory
A **Graph** is a collection of **nodes (vertices)** connected by **edges**. Graphs can be directed (one-way) or undirected (two-way), weighted (edges have costs) or unweighted. They can have cycles (cyclic) or not (DAG — Directed Acyclic Graph). The two main representations are: **Adjacency List** — a map where each node points to a list of its neighbors (space-efficient for sparse graphs, O(V+E) space), and **Adjacency Matrix** — a 2D grid where `matrix[u][v] = 1` means an edge exists (O(V²) space, used for dense graphs). In interviews, adjacency lists are almost always preferred. Graph traversal uses DFS (recursion or explicit stack) and BFS (queue).

### 🌍 Real-Life Analogy
Think of a graph like a **city road map**. Cities are nodes, roads are edges. A directed graph is like a **one-way street system**. A weighted graph is like roads with **travel time labels**. Dijkstra's algorithm is like a **GPS finding the shortest route** — it always expands the currently cheapest path, exactly like a MinHeap-based priority queue. BFS on an unweighted graph is like finding the **minimum number of train stops** between two stations.

```js
// --- Adjacency List (most common in interviews) ---
// From edge list:
const graph = new Map();
for (const [u, v] of edges) {
  if (!graph.has(u)) graph.set(u, []);
  if (!graph.has(v)) graph.set(v, []);
  graph.get(u).push(v);
  graph.get(v).push(u); // remove for directed
}

// --- Adjacency Matrix (for dense graphs, rarely used) ---
const matrix = Array.from({length: n}, () => new Array(n).fill(0));
matrix[u][v] = 1;
```

### 🎯 Interview Questions
> 1. **When would you use BFS over DFS for a graph traversal?**
>    - Use BFS when you need **shortest path in an unweighted graph** (BFS guarantees minimum steps). Use DFS when you need to explore **all paths**, detect cycles, or do topological sort. BFS uses O(V) extra space for the queue; DFS uses O(V) stack space.
> 2. **What is the difference between an adjacency list and adjacency matrix? When would you choose one over the other?**
>    - Adjacency list: O(V+E) space, O(degree) to find neighbors. Adjacency matrix: O(V²) space, O(1) to check if edge exists. Use matrix for dense graphs (many edges) or when edge lookup speed is critical; list for sparse graphs (most interview problems).
> 3. **What is a topological sort and when is it used?**
>    - Ordering of nodes in a DAG where every edge points from an earlier node to a later one. Used for task scheduling, build order, course prerequisites. Two approaches: DFS post-order (reverse), or Kahn's BFS (remove nodes with in-degree 0 iteratively).
> 4. **What is Union-Find (Disjoint Set Union) and what problems does it solve?**
>    - A data structure that tracks which elements belong to the same group/component. Supports `union(x,y)` and `find(x)` in near O(1) with path compression + union by rank. Used for: detecting cycles in undirected graphs (LC #684), counting connected components (LC #323), minimum spanning tree (Kruskal's).

---

## 1️⃣3️⃣ ES6+ Features Used Heavily in DSA

### 📖 Theory
ES6+ (ECMAScript 2015 and beyond) introduced syntax features that make JavaScript much cleaner for algorithmic problem solving. **Destructuring** lets you unpack arrays and objects in one line — critical for looping over Map entries or edge lists. **Spread/Rest operators** (`...`) let you copy arrays, merge collections, or pass arrays as function arguments. **Arrow functions** provide concise syntax for callbacks (sorting, filtering). **Nullish coalescing** (`??`) and **optional chaining** (`?.`) prevent null reference errors during tree/graph traversal — writing `node?.left?.val` is much safer than `node && node.left && node.left.val`.

### 🌍 Real-Life Analogy
ES6+ features are like **keyboard shortcuts in your IDE**. You could do everything without them (the long way), but they make you dramatically faster and reduce errors. Destructuring is like **auto-import** — instead of writing `const key = pair[0]; const val = pair[1]`, you write `const [key, val] = pair`. Optional chaining is like having **auto-null-check protection** — your code doesn't crash when a node doesn't exist, it just returns `undefined`.

```js
// Destructuring in loops
for (const [i, val] of arr.entries()) { ... }
for (const [key, val] of map) { ... }

// Default parameters
function dfs(node, depth = 0) { ... }

// Arrow functions (common in callbacks)
arr.sort((a, b) => a - b);

// Nullish coalescing (safe default)
const val = map.get(key) ?? 0;

// Optional chaining (safe navigation)
node?.left?.val

// Logical assignment
map.set(key, (map.get(key) ?? 0) + 1);

// Object shorthand
const result = { val, left, right };

// Computed property names
const obj = { [key]: value };

// Array/Object spread for immutable updates
const newArr = [...arr, newVal];
const newObj = { ...obj, key: newVal };
```

### 🎯 Interview Questions
> 1. **What is the difference between `for...of` and `for...in` in JavaScript?**
>    - `for...of` iterates over **values** of an iterable (array, string, Map, Set). `for...in` iterates over **enumerable property keys** of an object — avoid it for arrays in DSA (it also picks up prototype properties and gives string keys, not number indices).
> 2. **What does the nullish coalescing operator `??` do and how is it different from `||`?**
>    - `??` returns the right side only if the left side is `null` or `undefined`. `||` returns the right side if the left is any falsy value (0, '', false, null, undefined). In DSA: `map.get(key) ?? 0` is safer than `map.get(key) || 0` because `|| 0` would replace a legitimate count of 0.
> 3. **How does optional chaining `?.` prevent runtime errors in tree traversal?**
>    - `node?.left?.val` short-circuits and returns `undefined` instead of throwing a TypeError if `node` or `node.left` is null/undefined. This avoids writing `node && node.left && node.left.val`.
> 4. **What is the difference between shallow copy and deep copy? How does spread `[...arr]` copy arrays?**
>    - Spread creates a **shallow copy** — top-level values are copied, but nested objects/arrays are still references. For 2D arrays: `[...grid]` copies the outer array but inner arrays are shared. Deep copy requires `JSON.parse(JSON.stringify(obj))` or `structuredClone(obj)` (modern JS).

---

## 1️⃣4️⃣ Time & Space Complexity Quick Reference

### 📖 Theory
**Time complexity** describes how an algorithm's runtime grows relative to input size `n`. **Space complexity** describes how much extra memory it uses. Both use **Big-O notation** which expresses the upper bound (worst case). In interviews, you're expected to state both after writing your solution. The key insight: **O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(2^n) < O(n!)**. To estimate if your solution is fast enough: multiply your Big-O by the input size and compare with ~10^8 operations per second (LeetCode's rough limit). If n = 10^5 and your solution is O(n²), that's 10^10 operations — way too slow.

### 🌍 Real-Life Analogy
Think of time complexity like **ways to find a name in a phone book**: O(1) = you know the exact page number. O(log n) = binary search — open the middle, decide which half, repeat. O(n) = flip through every page one by one. O(n²) = for each page, compare with every other page. A phone book with 10 billion names can be searched in ~33 steps with O(log n) binary search vs 10 billion steps linearly. That's the power of good algorithm design — and exactly what interviewers are testing.

| Operation | Array | Map/Set | Sorted Array | Heap |
|-----------|-------|---------|-------------|------|
| Access | O(1) | — | O(1) | O(1) peek |
| Search | O(n) | O(1) | O(log n) | O(n) |
| Insert | O(n) | O(1) | O(n) | O(log n) |
| Delete | O(n) | O(1) | O(n) | O(log n) |

| Complexity | n=10^4 | n=10^5 | n=10^6 |
|-----------|--------|--------|--------|
| O(n²) | ✅ | ❌ | ❌ |
| O(n log n) | ✅ | ✅ | ✅ |
| O(n) | ✅ | ✅ | ✅ |
| O(log n) | ✅ | ✅ | ✅ |

> LeetCode time limit: ~10^8 operations per second. Plan accordingly.

### 🎯 Interview Questions
> 1. **What is the difference between O(n) and O(n²) complexity? Give a concrete example.**
>    - O(n): single loop over n elements (finding max). O(n²): nested loop (bubble sort, brute-force two-sum). For n=10^5: O(n) = 100,000 ops (fast); O(n²) = 10^10 ops (TLE). Always look for a way to reduce the inner loop using a HashSet or sorted structure.
> 2. **Your solution works but gets a Time Limit Exceeded. What is your optimization thought process?**
>    - (1) Identify the bottleneck — which loop/operation is repeated unnecessarily? (2) Can a HashMap/Set reduce O(n) lookup to O(1)? (3) Can sorting + binary search replace brute force? (4) Can a sliding window or prefix sum eliminate nested loops? (5) Can memoization eliminate repeated recursive calls?
> 3. **What is the space complexity of DFS on a balanced binary tree vs a skewed tree?**
>    - Balanced: O(log n) stack space (height of tree). Skewed (worst case, like a linked list): O(n) stack space. This is why deep recursion on skewed trees can cause stack overflow.
> 4. **When is it acceptable to trade space for time in DSA?**
>    - Almost always in interviews — extra space is usually cheap (O(n) auxiliary space is fine). Common trades: HashMap for O(1) lookup instead of O(n) search; prefix sum array to answer range queries in O(1) instead of O(n); memoization table to avoid recomputation. The only time to avoid extra space is when the problem explicitly asks for O(1) space.

---

# PART 2: DSA Topics, Patterns & LeetCode Problems

> Each topic: Pattern explanation → Key JS template → LeetCode problem numbers (⭐ = must do)

---

## 📦 Topic 1: Arrays & Hashing

### 📖 Theory
Arrays store elements in **contiguous memory**, giving O(1) random access by index. Hashing maps any key to a fixed-size integer (a bucket index) using a hash function, enabling O(1) average insert, lookup, and delete. The core idea of "Array + Hashing" is: **scan the array once (O(n)) while storing information in a HashMap so each lookup is O(1) instead of O(n)**. This converts naïve O(n²) brute-force problems into O(n) solutions. The frequency counter and the "complement" pattern (seen in Two Sum) are the two most common HashTable tricks in all of DSA.

### 🌍 Real-Life Analogy
Imagine you work at a **post office** sorting thousands of letters (array). Without any system, finding if "Letter to John" exists means checking every letter one by one — O(n). A HashMap is like a **pigeonhole board** — each name maps to a specific slot. Once the letter goes in the slot, finding it later is instant — O(1). Frequency counting is like a **tally chart** at an election booth: as each vote arrives you mark one tally, and at the end you know exactly how many votes each candidate got without re-reading the pile.

**Pattern**: Use a Map or plain object to trade O(n) space for O(1) lookup time.
**When to use**: Counting frequencies, finding pairs, detecting duplicates.

```js
// Frequency map pattern
const freq = {};
for (const n of nums) freq[n] = (freq[n] || 0) + 1;
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 49 | Group Anagrams | Medium | Sorted key HashMap |
| ⭐ 347 | Top K Frequent Elements | Medium | Heap / Bucket sort |
| ⭐ 238 | Product of Array Except Self | Medium | Prefix × Suffix |
| ⭐ 128 | Longest Consecutive Sequence | Medium | HashSet |
| 217 | Contains Duplicate | Easy | HashSet |
| 242 | Valid Anagram | Easy | Freq array |
| 271 | Encode and Decode Strings | Medium | Delimiter design |
| 36 | Valid Sudoku | Medium | Row/Col/Box sets |

### 🎯 Interview Questions
> 1. **Explain the Two Sum solution. Why is HashMap O(n) better than sorting + two pointers O(n log n)?**
>    - HashMap: scan once, for each `num` check if `target - num` exists in map, else store `num`. O(n) time, O(n) space. Sorting + two pointers is O(n log n) and doesn't preserve original indices. HashMap wins when indices matter or when sorting isn't free.
> 2. **How would you solve "Find all duplicates in an array" in O(n) time and O(1) extra space?**
>    - Since values are in range [1, n], use the array itself as a hash: for each `num`, negate `arr[abs(num)-1]`. If it's already negative, `abs(num)` is a duplicate. This is a classic "array as hash" trick. (LC #442)
> 3. **How does "Group Anagrams" (LC #49) work? What is the key insight?**
>    - Sort each word alphabetically — anagrams produce the same sorted key. Use that key in a HashMap to group words. Time O(n × k log k) where k = max word length.
> 4. **What is the "prefix sum" technique and when would you use it?**
>    - Precompute `prefix[i] = sum of arr[0..i]`. Range sum query `[l, r]` becomes `prefix[r] - prefix[l-1]` in O(1). Used in "Subarray Sum Equals K" (LC #560) and range problems.
> 5. **Why does LC #128 (Longest Consecutive Sequence) need a HashSet and not sorting?**
>    - Sorting would be O(n log n). With a Set, for each number `n`, only start counting if `n-1` is NOT in the set (it's the start of a sequence). This guarantees each sequence is counted only once — O(n) total.

---

## 👉 Topic 2: Two Pointers

### 📖 Theory
The two pointers technique uses **two index variables that move through the data structure** — typically from opposite ends toward the center, or at different speeds (fast/slow). It eliminates the need for a nested loop, reducing O(n²) brute force to O(n). The key decision in every two-pointer problem is: **which pointer do I move and in what direction?** Usually: if the current pair satisfies the constraint, one pointer moves toward the answer; if it violates it, the other moves. This technique almost always requires the array to be **sorted first** (or the problem already guarantees sorted input).

### 🌍 Real-Life Analogy
Imagine **two friends searching a bookshelf** for two books whose prices add to exactly ₹500. The books are sorted by price. Friend A starts from the cheapest end, Friend B from the most expensive. If their combined price > ₹500, Friend B steps left (cheaper). If < ₹500, Friend A steps right (more expensive). They only ever walk the shelf once total — O(n). This is exactly Two Sum II. Contrast with two people independently walking the whole shelf for every book — O(n²) brute force.

**Pattern**: Start with l=0, r=n-1 or two pointers on different arrays. Move based on condition.
**When to use**: Sorted arrays, palindrome, pair sum, container problems.

```js
let l = 0, r = arr.length - 1;
while (l < r) {
  if (condition) l++;
  else r--;
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 125 | Valid Palindrome | Easy | Two pointers inward |
| ⭐ 15 | 3Sum | Medium | Sort + two pointers |
| ⭐ 11 | Container With Most Water | Medium | Max area, shrink smaller |
| ⭐ 42 | Trapping Rain Water | Hard | Left/right max arrays |
| 167 | Two Sum II (sorted) | Medium | Classic two pointer |
| 26 | Remove Duplicates from Sorted Array | Easy | Slow/fast pointer |
| 88 | Merge Sorted Array | Easy | Merge from back |

### 🎯 Interview Questions
> 1. **Why do we sort the array first in 3Sum (LC #15)? What does sorting enable?**
>    - Sorting allows two-pointer to work on the remaining sub-array after fixing one element. It also makes it easy to skip duplicates by checking `if (i > 0 && nums[i] === nums[i-1]) continue` — preventing duplicate triplets without using a Set.
> 2. **In "Container With Most Water" (LC #11), why is it always correct to move the shorter pointer?**
>    - Area = min(height[l], height[r]) × (r - l). Moving the longer pointer can only decrease width while min-height stays the same or decreases — guaranteed worse. Moving the shorter pointer is the only hope of finding a taller wall that compensates. This greedy proof makes two pointers correct here.
> 3. **What is the slow/fast pointer pattern? Give two use cases.**
>    - Slow moves 1 step, fast moves 2. Use cases: (1) Find middle of linked list — when fast hits end, slow is at middle. (2) Detect cycle — if there's a cycle, fast eventually catches slow (Floyd's Algorithm, LC #141).
> 4. **How would you remove duplicates from a sorted array in-place using two pointers?**
>    - `slow` pointer tracks the position of the last unique element. `fast` scans ahead. When `arr[fast] !== arr[slow]`, increment slow and copy: `arr[slow] = arr[fast]`. Return `slow + 1` as the new length. O(n) time, O(1) space. (LC #26)

---

## 🪟 Topic 3: Sliding Window

### 📖 Theory
Sliding window is a two-pointer pattern where both pointers move in the **same direction** (left to right), forming a "window" of elements. The window **expands** by moving the right pointer and **shrinks** by moving the left pointer when a constraint is violated. This converts O(n²) brute-force "check all subarrays" problems into O(n) because every element is added and removed from the window at most once. There are two types: **fixed-size window** (both pointers move together, window size is constant) and **variable-size window** (shrink left until valid, then check answer).

### 🌍 Real-Life Analogy
Think of a **train moving through a city**. The train has fixed carriages (window). As it moves forward (right pointer), new passengers board from the front station. If the train gets too crowded (constraint violated), passengers exit from the rear station (left pointer moves). The "answer" is the state of the train at the moment it's most optimal — longest, heaviest, or has the right passengers. The key: the train never reverses — so every station is visited only once = O(n).

**Pattern**: Expand right, shrink left when constraint violated. Track window state.
**When to use**: Substring/subarray problems with a constraint (max length, no repeat, etc.)

```js
let l = 0, windowState = {};
for (let r = 0; r < s.length; r++) {
  // add s[r] to window
  while (windowConstraintViolated) {
    // remove s[l] from window
    l++;
  }
  // update answer
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 3 | Longest Substring Without Repeating Chars | Medium | Set/Map window |
| ⭐ 76 | Minimum Window Substring | Hard | Char count, shrink |
| ⭐ 239 | Sliding Window Maximum | Hard | Monotonic deque |
| 424 | Longest Repeating Character Replacement | Medium | Freq + max count |
| 567 | Permutation in String | Medium | Fixed-size window |
| 121 | Best Time to Buy and Sell Stock | Easy | Min so far |
| 643 | Maximum Average Subarray I | Easy | Fixed window sum |

### 🎯 Interview Questions
> 1. **What is the time complexity of the sliding window pattern and why?**
>    - O(n). Each element is added to the window once (right pointer moves right n times) and removed at most once (left pointer moves right at most n times). Total operations ≤ 2n = O(n), regardless of how many times the while-loop shrinks.
> 2. **Explain how "Minimum Window Substring" (LC #76) works.**
>    - Use a frequency map of target chars needed. Expand `r`, decrement need count when a required char is found. When all chars are covered (`formed === required`), shrink from `l` to minimize window, update answer, restore need count when char leaves window. O(n) time.
> 3. **What is the key insight in "Longest Repeating Character Replacement" (LC #424)?**
>    - A window is valid if `(windowSize - maxFreqChar) <= k`. Track the max frequency of any char in the window. If the number of chars to replace exceeds k, shrink left. We never need to decrease `maxFreq` — only care if it can increase.
> 4. **How does the Monotonic Deque solve "Sliding Window Maximum" (LC #239)?**
>    - Maintain a deque of indices in decreasing order of values. Before adding `r`, pop from the back any index whose value is smaller (they'll never be a future max). Pop from front any index outside the window. The front is always the current window's max. O(n) total.

---

## 📚 Topic 4: Stack

### 📖 Theory
A Stack (LIFO) becomes powerful in DSA when used as a **Monotonic Stack** — a stack that maintains elements in strictly increasing or strictly decreasing order. When a new element breaks the monotonic property, elements are popped from the stack. **The moment an element is popped, we know its "next greater" or "next smaller" element** — it's the element that caused the pop. This gives O(n) solutions to problems that naïvely require O(n²) nested comparisons. Every element is pushed once and popped once = O(n) total.

### 🌍 Real-Life Analogy
Think of a **stock market dashboard** showing live stock prices. A decreasing monotonic stack is like tracking "days since a higher price" — the "Daily Temperatures" problem (LC #739). As today's temperature arrives, pop every previous colder day from the stack (their "wait" is now over — today is warmer). The stack at any point contains indices of days that are still "waiting" for a warmer day. Each day enters and exits the stack exactly once — O(n) total work.

**Pattern**: Monotonic stack — maintain increasing or decreasing stack.
**When to use**: Next greater/smaller element, histogram, valid brackets.

```js
const stack = [];
for (let i = 0; i < arr.length; i++) {
  while (stack.length && arr[stack[stack.length-1]] < arr[i]) {
    const idx = stack.pop();
    // process: next greater for idx is i
  }
  stack.push(i);
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 20 | Valid Parentheses | Easy | Classic stack |
| ⭐ 155 | Min Stack | Medium | Stack + min tracking |
| ⭐ 739 | Daily Temperatures | Medium | Monotonic stack (dec) |
| ⭐ 84 | Largest Rectangle in Histogram | Hard | Monotonic stack |
| ⭐ 22 | Generate Parentheses | Medium | Backtracking + stack |
| 150 | Evaluate Reverse Polish Notation | Medium | Operand stack |
| 853 | Car Fleet | Medium | Stack on sorted data |
| 85 | Maximal Rectangle | Hard | Histogram on each row |
| 394 | Decode String | Medium | Two stacks |
| 496 | Next Greater Element I | Easy | Monotonic + map |

### 🎯 Interview Questions
> 1. **How does a monotonic decreasing stack help solve "Daily Temperatures" (LC #739)?**
>    - Store indices in a decreasing-temperature stack. For each day `i`, pop all indices `j` where `temp[j] < temp[i]` — their answer is `i - j`. Push `i`. Each index is pushed/popped once → O(n). Without this, it's O(n²) brute force.
> 2. **How would you design a Min Stack (LC #155) that supports getMin() in O(1)?**
>    - Use two stacks: `mainStack` and `minStack`. On push: push to main, push `min(val, minStack.top)` to minStack. On pop: pop both. `getMin()` = `minStack.top`. Every operation O(1), O(n) space.
> 3. **Explain the approach for "Largest Rectangle in Histogram" (LC #84).**
>    - Use an increasing monotonic stack storing indices. When current bar is shorter than stack top, pop and calculate area: `height[popped] × (currentIndex - stack.top - 1)`. Append sentinel 0-height bar at end to flush all remaining bars. O(n).
> 4. **When should you store indices in the stack vs actual values?**
>    - Store **indices** when you need to compute distances (width of histogram, days waited) or when you need to reconstruct the original array value. Store **values** when you only care about the value itself (min tracking, operand evaluation).

---

## 🔍 Topic 5: Binary Search

### 📖 Theory
Binary search works by **halving the search space** at each step, achieving O(log n) instead of O(n). The key invariant: after every iteration, the answer is guaranteed to be within `[l, r]`. The classic form searches a sorted array for a target. The advanced form — **"binary search on the answer"** — searches the answer space (min to max possible value) using a `feasible(mid)` function that checks if a candidate answer works. If `feasible(mid)` is true, try smaller (r = mid). If false, must go larger (l = mid + 1). Whenever you see "find the minimum X such that [condition]", think binary search on the answer.

### 🌍 Real-Life Analogy
Classic binary search is like the **"guess the number" game** — your friend picks a number 1–1000. You guess 500, they say "lower." You guess 250, "higher." You guess 375… In 10 guesses you find any number in 1–1000 (log₂1000 ≈ 10). Binary search on answer is like **calibrating a machine**: you binary search for the minimum speed setting at which a robot can complete a task — too slow → fail (infeasible), fast enough → feasible, try even slower.

**Pattern**: Left=0, right=n-1. Shrink half based on condition. Key: decide which half to discard.
**When to use**: Sorted arrays, "find min/max that satisfies condition" problems.

```js
let l = 0, r = n - 1;
while (l <= r) {
  const mid = Math.floor((l + r) / 2);
  if (arr[mid] === target) return mid;
  else if (arr[mid] < target) l = mid + 1;
  else r = mid - 1;
}
// Binary search on answer (feasibility function):
let l = minVal, r = maxVal;
while (l < r) {
  const mid = Math.floor((l + r) / 2);
  if (feasible(mid)) r = mid;
  else l = mid + 1;
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 704 | Binary Search | Easy | Classic template |
| ⭐ 33 | Search in Rotated Sorted Array | Medium | Identify sorted half |
| ⭐ 153 | Find Minimum in Rotated Sorted Array | Medium | Compare with right |
| ⭐ 875 | Koko Eating Bananas | Medium | BS on answer |
| ⭐ 4 | Median of Two Sorted Arrays | Hard | BS on partition |
| 74 | Search a 2D Matrix | Medium | Treat as 1D array |
| 981 | Time Based Key-Value Store | Medium | BS on timestamps |
| 162 | Find Peak Element | Medium | BS to peak |
| 34 | Find First and Last Position | Medium | Two BS calls |
| 1011 | Capacity to Ship Packages | Medium | BS on capacity |
| 410 | Split Array Largest Sum | Hard | BS on answer |

### 🎯 Interview Questions
> 1. **Why do we use `Math.floor((l + r) / 2)` instead of `(l + r) / 2` for midpoint?**
>    - Array indices must be integers. Also, `l + r` can overflow in languages like Java/C++ (though not in JS due to 64-bit floats). A safer form even in JS: `l + Math.floor((r - l) / 2)`.
> 2. **Explain "Binary Search on Rotated Sorted Array" (LC #33). What is the key insight?**
>    - At every midpoint, one half is always sorted. Check if left half is sorted (`arr[l] <= arr[mid]`). If target is in that sorted half, search there; else search the other half. This works because rotation only breaks one boundary.
> 3. **What does "Binary Search on Answer" mean? Give an example.**
>    - Instead of searching for a position in an array, you search for the answer value itself. Example: LC #875 Koko — binary search over eating speeds from 1 to max(piles). `feasible(speed)` = can Koko eat all piles in h hours at this speed? O(n log(max)) total.
> 4. **What is the difference between `while (l <= r)` and `while (l < r)` in binary search?**
>    - `l <= r` is used for finding an exact target — loop exits when `l > r` (not found). `l < r` is used for minimization/maximization (BS on answer) — loop exits when `l == r`, which is the answer. Use `l < r` when there's no explicit "return mid" — just converge to boundary.

---

## 🔗 Topic 6: Linked List

### 📖 Theory
A Linked List is a sequence of nodes where each node holds a value and a reference (pointer) to the next node. Unlike arrays, there is **no random access** — you must traverse from the head. The key patterns are: **Dummy Node** (prepend a fake head to simplify edge cases where the head itself may change), **Fast/Slow Pointers** (Floyd's algorithm for cycle detection and midpoint finding), and **In-Place Reversal** (three-pointer technique: prev, cur, next). LRU Cache (LC #146) — one of the most asked design questions — combines a HashMap with a Doubly Linked List to achieve O(1) get and put.

### 🌍 Real-Life Analogy
A Linked List is like a **scavenger hunt** — each clue (node) tells you where the next clue is. You can't jump to clue #7 directly; you must follow from the start. The fast/slow pointer is like **two runners on a circular track** — if the track loops (cycle), the faster runner eventually laps the slower one. The "dummy node" trick is like having a **phantom car at the front of a convoy** — even if the lead car (head) changes, the phantom car's pointer always gives you a stable reference to the whole convoy.

**Pattern**: Dummy node for edge cases. Fast/slow pointers for cycle/midpoint.
**When to use**: Any LL problem — always draw it first.

```js
// Dummy node pattern (handles head changes cleanly)
const dummy = new ListNode(0);
dummy.next = head;
let cur = dummy;

// Fast/slow pointer
let slow = head, fast = head;
while (fast && fast.next) {
  slow = slow.next;
  fast = fast.next.next;
}
// slow is at midpoint
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 206 | Reverse Linked List | Easy | Iterative/recursive |
| ⭐ 21 | Merge Two Sorted Lists | Easy | Dummy node |
| ⭐ 141 | Linked List Cycle | Easy | Fast/slow pointer |
| ⭐ 19 | Remove Nth Node From End | Medium | Two pointers (gap n) |
| ⭐ 143 | Reorder List | Medium | Mid + reverse + merge |
| ⭐ 146 | LRU Cache | Medium | HashMap + Doubly LL |
| 138 | Copy List with Random Pointer | Medium | Map old→new nodes |
| 2 | Add Two Numbers | Medium | Carry simulation |
| 287 | Find the Duplicate Number | Medium | Floyd's cycle |
| 23 | Merge K Sorted Lists | Hard | Heap/Divide conquer |
| 25 | Reverse Nodes in K-Group | Hard | Group reversal |
| 142 | Linked List Cycle II | Medium | Floyd's entry point |

### 🎯 Interview Questions
> 1. **How do you reverse a Linked List iteratively? Walk through the three-pointer approach.**
>    - Maintain `prev = null`, `cur = head`. In each iteration: save `next = cur.next`, set `cur.next = prev`, advance `prev = cur`, `cur = next`. When `cur` is null, `prev` is the new head. O(n) time, O(1) space.
> 2. **How does "Remove Nth Node from End" (LC #19) work in one pass?**
>    - Use two pointers with a gap of n. Move `fast` n steps ahead first. Then move both `slow` and `fast` together until `fast` reaches null. `slow` is now at the node just before the target — set `slow.next = slow.next.next`. Using a dummy node avoids edge case when the head itself is removed.
> 3. **How would you implement an LRU Cache (LC #146) with O(1) get and put?**
>    - HashMap maps keys to doubly linked list nodes (O(1) lookup). DLL maintains usage order — most recent at head, least recent at tail. On `get`: move node to head. On `put`: if key exists update + move to head; else insert at head. If over capacity, remove tail node and its HashMap entry.
> 4. **How does Floyd's Cycle Detection find the entry point of a cycle (LC #142)?**
>    - After slow and fast meet inside the cycle, reset one pointer to head. Move both one step at a time — they will meet exactly at the cycle's entry point. Mathematical proof: distance from head to entry = distance from meeting point to entry (along cycle direction).

---

## 🌳 Topic 7: Trees — Binary Tree & BST

### 📖 Theory
Trees are hierarchical data structures. Every tree problem reduces to one question: **"What information do I need from the left subtree and right subtree to compute the answer for the current node?"** That is the postorder DFS mindset. For BST problems, always exploit the BST property: inorder traversal gives sorted order; at each node you can eliminate one subtree entirely based on comparison. The most common tree pattern is **DFS with a global variable** — the recursive function returns a local value (e.g., height), while a global variable tracks the final answer (e.g., max path sum or diameter) by combining left and right results at each node.

### 🌍 Real-Life Analogy
Think of a binary tree like a **company org chart** with a CEO at the root. DFS preorder = visiting a manager before their team (like a top-down performance review briefing). DFS inorder = in a BST, it's like reading employees in salary order. DFS postorder = bottom-up — each employee submits their report before their manager summarises it (like calculating subtree sizes). BFS = conducting interviews floor by floor — all on level 1 first, then level 2, etc. (like a company all-hands by seniority level).

**Pattern**: DFS (recursive) for most. BFS (queue) for level-order.
**When to use**: Any tree problem — decide DFS vs BFS first.

```js
// DFS — preorder template
function dfs(node) {
  if (!node) return;
  // process node (preorder)
  dfs(node.left);
  // process node (inorder)
  dfs(node.right);
  // process node (postorder)
}

// BFS — level order
const queue = [root];
while (queue.length) {
  const size = queue.length;   // process one level
  for (let i = 0; i < size; i++) {
    const node = queue.shift();
    if (node.left) queue.push(node.left);
    if (node.right) queue.push(node.right);
  }
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 226 | Invert Binary Tree | Easy | DFS swap |
| ⭐ 104 | Maximum Depth of Binary Tree | Easy | DFS postorder |
| ⭐ 543 | Diameter of Binary Tree | Easy | DFS, max left+right |
| ⭐ 102 | Binary Tree Level Order Traversal | Medium | BFS |
| ⭐ 235 | LCA of Binary Search Tree | Medium | Compare with root |
| ⭐ 98 | Validate Binary Search Tree | Medium | Min/max bounds |
| ⭐ 105 | Construct Tree from Preorder+Inorder | Medium | Recursive split |
| ⭐ 124 | Binary Tree Maximum Path Sum | Hard | DFS, global max |
| ⭐ 297 | Serialize and Deserialize Binary Tree | Hard | BFS/DFS encoding |
| 100 | Same Tree | Easy | Recursive compare |
| 572 | Subtree of Another Tree | Easy | Recursive compare |
| 199 | Binary Tree Right Side View | Medium | BFS last of level |
| 1448 | Count Good Nodes in Binary Tree | Medium | DFS with max |
| 230 | Kth Smallest Element in BST | Medium | Inorder traversal |
| 110 | Balanced Binary Tree | Easy | DFS height check |
| 236 | LCA of Binary Tree | Medium | DFS, check subtrees |

### 🎯 Interview Questions
> 1. **What is the difference between tree height and tree depth? How do you compute max depth?**
>    - Depth of a node = edges from root to that node (root depth = 0). Height = edges from node to deepest leaf (leaf height = 0). Max depth = `1 + max(dfs(left), dfs(right))` with base case `dfs(null) = 0`. LC #104.
> 2. **How does "Binary Tree Maximum Path Sum" (LC #124) work? Why is a global variable needed?**
>    - The recursive function returns the max gain from going through one child only (can't split). But the answer might use both children at any node: `left + node.val + right`. Since we can't return both values from the recursion, we store the best "both-children" value in a global max. Classic postorder DFS with global pattern.
> 3. **How do you find the Lowest Common Ancestor (LCA) of two nodes in a binary tree (LC #236)?**
>    - DFS: if current node is null, p, or q → return it. Recurse left and right. If both return non-null → current node is LCA. If only one returns non-null → that side contains both nodes, return it. Elegant one-pass O(n) solution.
> 4. **How would you serialize and deserialize a binary tree (LC #297)?**
>    - BFS serialization: level-order with `null` markers for missing nodes. Deserialization: rebuild with a queue of nodes, dequeue parent, enqueue children by reading next two values from the serialized string. DFS (preorder) is simpler to implement recursively.

---

## 🏔️ Topic 8: Heap / Priority Queue

### 📖 Theory
A Heap is the go-to structure whenever you need **repeated access to the minimum or maximum of a dynamic dataset**. The two most important patterns are: (1) **Fixed-size K heap** — maintain a MinHeap of size K while scanning; at the end the root is the Kth largest. (2) **Two heaps** — a MaxHeap of the lower half and a MinHeap of the upper half to find the running median (LC #295). The "Top K frequent elements" problem often teaches a third pattern: **bucket sort** — if values are bounded, use the count as an array index instead of a heap, achieving O(n) instead of O(n log K).

### 🌍 Real-Life Analogy
A MinHeap is like an **emergency room triage queue** — patients are prioritised by severity (lower number = higher priority). A new patient arriving doesn't go to the end of the line; they're placed by priority. The doctor always treats the most critical patient first (O(1) peek at root). Adding/removing a patient re-adjusts the queue in O(log n). The "two heaps for median" is like two sorted queues — VIP seats (upper half) and general seats (lower half) — always balanced so you know the median in O(1) from the tops.

**Pattern**: MinHeap for K-largest. MaxHeap (negate) for K-smallest.
**When to use**: "Top K", "K closest", "K-th largest/smallest", streaming data.

```js
// Top K largest → use MinHeap of size K
// Top K smallest → use MaxHeap of size K (negate values)
// Kth largest = top of MinHeap after processing all elements

// Interview trick: sort for small datasets (n ≤ 10^4)
arr.sort((a,b) => b-a);
return arr[k-1]; // Kth largest
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 215 | Kth Largest Element in Array | Medium | MinHeap size K |
| ⭐ 295 | Find Median from Data Stream | Hard | Two heaps (min+max) |
| ⭐ 973 | K Closest Points to Origin | Medium | MaxHeap size K |
| ⭐ 621 | Task Scheduler | Medium | Greedy + MaxHeap |
| ⭐ 355 | Design Twitter | Medium | Heap + linked list |
| 703 | Kth Largest in a Stream | Easy | MinHeap size K |
| 1046 | Last Stone Weight | Easy | MaxHeap |
| 1985 | Find the Kth Largest Integer | Medium | MinHeap |
| 378 | Kth Smallest in Sorted Matrix | Medium | Heap BFS |

### 🎯 Interview Questions
> 1. **Why use a MinHeap of size K to find the Kth LARGEST element?**
>    - Keep only the K largest elements seen so far. If the new element is larger than the heap's min (root), pop min and push new element. Root of the MinHeap at the end is the smallest of the K largest = Kth largest. O(n log K) vs O(n log n) sorting.
> 2. **How does the "Two Heaps" approach solve Find Median from Data Stream (LC #295)?**
>    - `lo` = MaxHeap of the lower half. `hi` = MinHeap of the upper half. Keep them balanced (sizes differ by at most 1). On `addNum`: push to `lo`, then rebalance by pushing `lo.top` to `hi`, then re-balance sizes. `getMedian`: if sizes equal → average of both tops; else → top of the larger heap.
> 3. **When would you use bucket sort instead of a heap for Top K problems?**
>    - When values are bounded (e.g., frequencies range from 1 to n). Create a bucket array where `bucket[freq]` holds all elements with that frequency. Scan buckets from highest to lowest to get Top K. O(n) time vs O(n log K) for heap. LC #347 can be solved this way.
> 4. **How does Dijkstra's shortest path algorithm use a MinHeap?**
>    - Start with source at distance 0 in the heap. Each iteration: pop the node with minimum distance, update its unvisited neighbors' distances, push updated neighbors. This is essentially BFS but replacing the FIFO queue with a MinHeap (priority by distance). O((V+E) log V).

---

## 🌐 Topic 9: Graphs — BFS, DFS, Union Find

### 📖 Theory
A Graph is the most general data structure — trees and linked lists are special cases. The two traversal algorithms are: **BFS** (uses a queue, explores level by level, guarantees shortest path in unweighted graphs) and **DFS** (uses the call stack or explicit stack, explores deep before wide, used for cycle detection, topological sort, and connected components). **Union-Find (DSU)** is a specialized structure for grouping nodes into components with near-O(1) operations using path compression and union by rank. For weighted shortest paths: **Dijkstra** (non-negative weights, MinHeap) and **Bellman-Ford** (handles negative weights, DP-based).

### 🌍 Real-Life Analogy
Think of graphs as a **city metro network**. Stations = nodes, train lines = edges. **BFS** is like spreading a ripple on water — the first time you reach a station, it's via the shortest route. Used in navigation apps. **DFS** is like an explorer following one tunnel as deep as possible before backtracking — used to map unknown cave networks. **Union-Find** is like **grouping cities into states** — merging two cities' groups if they share a highway. Dijkstra is your **GPS for shortest driving time** — always expand the cheapest unvisited route next.

**Pattern**: Mark visited first. BFS for shortest path. DFS for connected components.
**When to use**: Grid problems, network connectivity, shortest path.

```js
// Grid DFS template (most common in interviews)
const visited = new Set();
function dfs(r, c) {
  if (r < 0 || r >= rows || c < 0 || c >= cols) return;
  if (visited.has(`${r},${c}`) || grid[r][c] === '0') return;
  visited.add(`${r},${c}`);
  dfs(r+1, c); dfs(r-1, c); dfs(r, c+1); dfs(r, c-1);
}

// BFS shortest path
const queue = [[startR, startC, 0]]; // [row, col, steps]
const visited = new Set();
while (queue.length) {
  const [r, c, steps] = queue.shift();
  for (const [dr, dc] of [[1,0],[-1,0],[0,1],[0,-1]]) {
    const nr = r+dr, nc = c+dc;
    // push if valid and unvisited
  }
}

// Union Find (Disjoint Set)
const parent = Array.from({length: n}, (_, i) => i);
const rank = new Array(n).fill(0);
function find(x) {
  if (parent[x] !== x) parent[x] = find(parent[x]); // path compression
  return parent[x];
}
function union(x, y) {
  const px = find(x), py = find(y);
  if (px === py) return false;
  if (rank[px] < rank[py]) parent[px] = py;
  else if (rank[px] > rank[py]) parent[py] = px;
  else { parent[py] = px; rank[px]++; }
  return true;
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 200 | Number of Islands | Medium | Grid DFS/BFS |
| ⭐ 207 | Course Schedule | Medium | Topological sort (cycle detect) |
| ⭐ 210 | Course Schedule II | Medium | Topological sort (Kahn's) |
| ⭐ 417 | Pacific Atlantic Water Flow | Medium | Reverse BFS from shores |
| ⭐ 684 | Redundant Connection | Medium | Union Find |
| ⭐ 127 | Word Ladder | Hard | BFS, shortest transform |
| ⭐ 743 | Network Delay Time | Medium | Dijkstra |
| ⭐ 787 | Cheapest Flights Within K Stops | Medium | Bellman-Ford |
| 695 | Max Area of Island | Medium | DFS + area count |
| 994 | Rotting Oranges | Medium | Multi-source BFS |
| 130 | Surrounded Regions | Medium | DFS from border |
| 133 | Clone Graph | Medium | DFS + HashMap |
| 323 | Number of Connected Components | Medium | Union Find / DFS |
| 261 | Graph Valid Tree | Medium | Union Find |
| 1584 | Min Cost to Connect All Points | Medium | Prim's / Kruskal's |
| 332 | Reconstruct Itinerary | Hard | Eulerian path (DFS) |
| 778 | Swim in Rising Water | Hard | Dijkstra / Binary search |

### 🎯 Interview Questions
> 1. **When do you use BFS vs DFS on a graph? Can both always find all connected nodes?**
>    - Both can traverse all reachable nodes. BFS guarantees shortest path (fewest edges) in unweighted graphs — use it for "minimum steps/hops" problems. DFS is simpler to implement recursively and is preferred for cycle detection, topological sort, and path enumeration. Neither works for weighted shortest path — use Dijkstra.
> 2. **How does topological sort work and when would you apply it? (LC #207, #210)**
>    - Kahn's algorithm: compute in-degree of each node. Push all zero-in-degree nodes to a queue. Process queue: dequeue a node, decrement neighbors' in-degrees, enqueue any that reach 0. If all nodes are processed → valid order exists (no cycle). If not → cycle detected. Used for build order, course prerequisites, task scheduling.
> 3. **What is Union-Find path compression and why does it matter?**
>    - Without compression: `find(x)` traverses up to O(n) parent links. With path compression, after finding root, set every node on the path to point directly to root. Next call on same node is O(1). Combined with union by rank, amortised complexity is nearly O(1) per operation (inverse Ackermann).
> 4. **How does multi-source BFS differ from single-source BFS? Give an example.**
>    - Single-source: start BFS from one node. Multi-source: pre-load multiple starting nodes into the queue simultaneously and BFS outward from all of them at once. Example: LC #994 Rotting Oranges — start BFS from all rotten oranges simultaneously; the minimum time is determined by the last fresh orange reached.

---

## 🧮 Topic 10: Dynamic Programming

### 📖 Theory
Dynamic Programming (DP) solves problems with **optimal substructure** (optimal solution builds on optimal sub-solutions) and **overlapping subproblems** (same subproblems are computed multiple times in naive recursion). The two approaches are: **Top-down (memoization)** — recursive + cache; and **Bottom-up (tabulation)** — iterative, fill dp table from base case up. The hardest part is defining the **state** — what does `dp[i]` or `dp[i][j]` represent? Once you define state clearly, the recurrence relation usually follows. Common DP categories: 1D (linear), 2D (two sequences/strings), Knapsack (include/exclude), Interval DP, and DP on trees/graphs.

### 🌍 Real-Life Analogy
DP is like **planning the cheapest route across a city using a map you've already explored**. Instead of re-exploring every path every time, you write down the cheapest cost to reach each intersection on a sticky note (the dp table). When you reach a new intersection, you look at your sticky notes for adjacent intersections and compute the best option — you never re-explore. The "overlapping subproblems" is the key insight: without the sticky notes (memoization), you'd walk the same streets a million times. With them, each street is visited only once.

**Pattern**: Define state → write recurrence → handle base case → optimize space if needed.
**When to use**: Optimal substructure + overlapping subproblems. Keywords: "minimum/maximum", "count ways", "can you reach".

```js
// 1D DP template
const dp = new Array(n + 1).fill(0);
dp[0] = base;
for (let i = 1; i <= n; i++) {
  dp[i] = recurrence(dp[i-1], dp[i-2], ...);
}

// 2D DP template
const dp = Array.from({length: m+1}, () => new Array(n+1).fill(0));
for (let i = 1; i <= m; i++) {
  for (let j = 1; j <= n; j++) {
    dp[i][j] = recurrence(dp[i-1][j], dp[i][j-1], ...);
  }
}
```

### 1D DP Problems
| # | Problem | Difficulty | Recurrence |
|---|---------|-----------|-----------|
| ⭐ 70 | Climbing Stairs | Easy | dp[i] = dp[i-1] + dp[i-2] |
| ⭐ 198 | House Robber | Medium | dp[i] = max(dp[i-1], dp[i-2]+nums[i]) |
| ⭐ 322 | Coin Change | Medium | dp[i] = min(dp[i-coin]+1) |
| ⭐ 300 | Longest Increasing Subsequence | Medium | dp[i] = max(dp[j]+1) j<i |
| ⭐ 139 | Word Break | Medium | dp[i] = dp[j] && word(j..i) |
| ⭐ 91 | Decode Ways | Medium | dp[i] based on 1 or 2 digits |
| 213 | House Robber II | Medium | Two passes (skip first/last) |
| 5 | Longest Palindromic Substring | Medium | Expand around center |
| 647 | Palindromic Substrings | Medium | Expand around center |
| 416 | Partition Equal Subset Sum | Medium | 0/1 Knapsack |
| 746 | Min Cost Climbing Stairs | Easy | dp[i] = min(dp[i-1], dp[i-2])+cost[i] |

### 2D DP Problems
| # | Problem | Difficulty | Recurrence |
|---|---------|-----------|-----------|
| ⭐ 1143 | Longest Common Subsequence | Medium | match: dp[i-1][j-1]+1, else max |
| ⭐ 72 | Edit Distance | Medium | insert/delete/replace |
| ⭐ 62 | Unique Paths | Medium | dp[i][j] = dp[i-1][j] + dp[i][j-1] |
| ⭐ 312 | Burst Balloons | Hard | Interval DP |
| ⭐ 10 | Regular Expression Matching | Hard | DP with .*  |
| 115 | Distinct Subsequences | Hard | dp[i][j] = dp[i][j-1] + dp[i-1][j-1] |
| 97 | Interleaving String | Medium | 2D DP on two strings |
| 518 | Coin Change II | Medium | Unbounded knapsack |
| 309 | Best Time with Cooldown | Medium | State machine DP |
| 494 | Target Sum | Medium | dp with + or - choice |

### 🎯 Interview Questions
> 1. **How do you identify that a problem should use DP instead of greedy or recursion?**
>    - Three signals: (1) The problem asks for "minimum/maximum/count of ways." (2) Future choices depend on past choices (optimal substructure). (3) Naive recursion recomputes the same sub-problems. If greedy always taking the local optimum doesn't work (coin change with arbitrary denominations), it's likely DP.
> 2. **Explain the recurrence for "Coin Change" (LC #322). What are the state and transition?**
>    - State: `dp[amount]` = min coins to make `amount`. Base: `dp[0] = 0`. Transition: for each coin, `dp[i] = min(dp[i], dp[i - coin] + 1)` if `i >= coin`. Fill from 1 to target amount. This is unbounded knapsack — coins can be reused.
> 3. **What is the difference between 0/1 Knapsack and Unbounded Knapsack? Which LC problems represent each?**
>    - 0/1 Knapsack: each item used at most once (LC #416 Partition Equal Subset Sum). Loop items outer, amounts inner, go RIGHT-TO-LEFT on amounts to prevent reuse. Unbounded Knapsack: items can be reused (LC #322 Coin Change, #518 Coin Change II). Loop amounts right-to-left OR outer/inner order differs.
> 4. **How does space optimization work in 2D DP problems like LCS (LC #1143)?**
>    - The 2D table `dp[i][j]` only depends on `dp[i-1][j]`, `dp[i][j-1]`, and `dp[i-1][j-1]`. So you only need the previous row. Use a 1D array and update it right-to-left (or use two rows). Reduces space from O(m×n) to O(n).

---

## 🔙 Topic 11: Backtracking

### 📖 Theory
Backtracking is **systematic trial-and-error with pruning** — try every possible choice, undo it (backtrack) if it leads to a dead end, then try the next choice. It builds the solution incrementally and abandons a partial solution ("prunes") as soon as it's determined it cannot lead to a valid complete solution. The template is always: **Choose → Recurse → Unchoose**. Backtracking is inherently exponential (O(2^n) or O(n!)), but pruning cuts a huge portion of the search space in practice. For combinations, iterate `start` to avoid duplicates. For permutations, use a `used[]` boolean array.

### 🌍 Real-Life Analogy
Backtracking is like solving a **Sudoku puzzle**. You try placing a number in a cell. If it violates the rules, you erase it (backtrack) and try the next number. If no number works, you backtrack further to the previous cell and try a different number there. The "pruning" is checking the rule before going deeper — you don't finish the entire grid before realising a move was wrong; you catch it early. A GPS that backtracks when it hits a dead-end road rather than completing the entire wrong route is the same idea.

**Pattern**: Choose → Explore → Unchoose. Always think: what's the base case? What choices do I have?
**When to use**: Permutations, combinations, subsets, constraint satisfaction.

```js
function backtrack(start, current, result) {
  if (baseCase) { result.push([...current]); return; }
  for (let i = start; i < choices.length; i++) {
    // CHOOSE
    current.push(choices[i]);
    // EXPLORE
    backtrack(i + 1, current, result);  // i+1 for combinations, i for with-repeat
    // UNCHOOSE
    current.pop();
  }
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 78 | Subsets | Medium | Backtrack, include/exclude |
| ⭐ 39 | Combination Sum | Medium | Backtrack, reuse allowed |
| ⭐ 46 | Permutations | Medium | Backtrack, all positions |
| ⭐ 79 | Word Search | Medium | DFS + visited grid |
| ⭐ 131 | Palindrome Partitioning | Medium | Backtrack + palindrome check |
| ⭐ 51 | N-Queens | Hard | Row-by-row placement |
| 90 | Subsets II | Medium | Sort + skip duplicates |
| 40 | Combination Sum II | Medium | Sort + skip duplicates |
| 47 | Permutations II | Medium | Sort + used[] array |
| 17 | Letter Combinations Phone | Medium | Backtrack over keypad |

### 🎯 Interview Questions
> 1. **What is the difference between Combinations (LC #39) and Permutations (LC #46)?**
>    - Combinations: order doesn't matter, no reuse of index — use `start` parameter, iterate forward. Permutations: order matters — use a `used[]` boolean, iterate from index 0 each time. Subsets (LC #78) is a combination without a target-size constraint — add current array to result at every recursive call.
> 2. **How do you handle duplicates in backtracking problems like Subsets II (LC #90)?**
>    - Sort the input first. In the loop, skip `if (i > start && nums[i] === nums[i-1]) continue`. This ensures a duplicate value is only used at its first occurrence in any position, preventing identical subsets.
> 3. **What is the time complexity of Permutations and why?**
>    - O(n × n!) — there are n! permutations and each takes O(n) to copy into result. Backtracking tree has n × (n-1) × (n-2) × ... × 1 leaf nodes = n! leaves. Total nodes in tree ≈ e × n! ≈ O(n!).
> 4. **How would you prune the backtracking tree in "Combination Sum" (LC #39)?**
>    - Sort candidates first. In the loop, `if (candidates[i] > remaining) break` — since candidates are sorted, all subsequent candidates are also too large. This cuts many branches early, making the practical runtime much faster than worst case.

---

## 🌴 Topic 12: Trie (Prefix Tree)

### 📖 Theory
A Trie (prefix tree) is a tree where **each path from root to a node represents a string prefix**. Each node has up to 26 children (one per letter) and a boolean `isEnd` flag. Insert and search are both O(L) where L is the word length — independent of how many words are stored (unlike HashMap which is still O(L) but with hashing overhead). Tries excel at prefix matching, autocomplete, and word search problems. The key advantage over a HashSet: a Trie lets you check if **any** stored word starts with a given prefix in O(L), whereas a HashSet requires storing all prefixes explicitly.

### 🌍 Real-Life Analogy
A Trie is like a **phone contacts app with predictive search**. Type "Ra" and it instantly shows "Rahul", "Raj", "Rakesh" — it's traversing the Trie down the 'R' → 'a' path and listing all words beneath. Each keystroke is one level deeper in the tree. An autocomplete search bar, a spell-checker, and an IP routing table all use Trie-like structures. Word Search II (LC #212) is like a **crossword puzzle** — you're searching the grid for words stored in a Trie, pruning paths that don't match any word prefix.

**Pattern**: Each node has children[26] and isEnd flag. Insert and search are O(L) where L=word length.
**When to use**: Autocomplete, prefix matching, word search in grid.

```js
class TrieNode {
  constructor() {
    this.children = {};   // or new Array(26).fill(null)
    this.isEnd = false;
  }
}
class Trie {
  constructor() { this.root = new TrieNode(); }
  insert(word) {
    let node = this.root;
    for (const c of word) {
      if (!node.children[c]) node.children[c] = new TrieNode();
      node = node.children[c];
    }
    node.isEnd = true;
  }
  search(word) {
    let node = this.root;
    for (const c of word) {
      if (!node.children[c]) return false;
      node = node.children[c];
    }
    return node.isEnd;
  }
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 208 | Implement Trie (Prefix Tree) | Medium | Build trie from scratch |
| ⭐ 212 | Word Search II | Hard | Trie + DFS on grid |
| 211 | Design Add and Search Words | Medium | Trie + wildcard DFS |
| 820 | Short Encoding of Words | Medium | Trie on reversed words |
| 1268 | Search Suggestions System | Medium | Trie + DFS for suggestions |

### 🎯 Interview Questions
> 1. **Why is a Trie faster than a HashSet for prefix-search operations?**
>    - HashSet gives O(1) exact lookup but O(L×n) for prefix search (check every word). Trie gives O(L) prefix lookup regardless of how many words are stored — just traverse the prefix path and explore all children below.
> 2. **How would you implement a Trie that supports wildcard search like `.` in "Design Add and Search Words" (LC #211)?**
>    - For normal chars, traverse the corresponding child. For `.`, recursively try all 26 children. This makes worst case O(26^L) but in practice words are short and sparse, so it's fast.
> 3. **How does "Word Search II" (LC #212) use a Trie for pruning?**
>    - Build a Trie of all words. DFS on the grid; at each cell, check if the current path exists as a Trie prefix. If not, prune immediately — don't explore further. This avoids exploring grid paths that can't possibly match any word. Key optimisation: delete words from Trie once found to avoid duplicate results.
> 4. **What is the space complexity of a Trie containing n words of average length L?**
>    - O(n × L × 26) in the worst case (no shared prefixes, dense children array). With a HashMap for children (sparse), it's O(n × L). In practice, shared prefixes significantly reduce space — this is Trie's main advantage over storing words in a flat list.

---

## 📐 Topic 13: Intervals

### 📖 Theory
Interval problems involve ranges `[start, end]` and usually require determining overlaps, merges, or scheduling. The universal first step is **sorting by start time** — this converts an unordered set of intervals into a sequence where overlaps are always between adjacent intervals (after sorting). Two intervals `[a,b]` and `[c,d]` overlap if `c <= b` (next interval starts before current one ends). The merged result is `[a, max(b,d)]`. For scheduling (minimum rooms/resources), use a **MinHeap of end times** — greedily assign each new meeting to the earliest-ending room, or open a new room if all are occupied.

### 🌍 Real-Life Analogy
Think of intervals as **calendar meeting slots**. Merge Intervals is like a **calendar app consolidating overlapping meetings** into one block — "10-11am" + "10:30-12pm" → "10-12pm". Meeting Rooms II (LC #253) is like a **conference centre manager** deciding how many rooms to book. Sort meetings by start time. Use a MinHeap of room end-times. For each new meeting: if it starts after the earliest-ending room frees up, reuse that room (update heap). Otherwise, add a new room. Heap size at the end = minimum rooms needed.

**Pattern**: Sort by start time. Merge if overlap (cur.start ≤ prev.end). Check non-overlap for scheduling.

```js
intervals.sort((a, b) => a[0] - b[0]);
const merged = [intervals[0]];
for (const [s, e] of intervals.slice(1)) {
  const last = merged[merged.length - 1];
  if (s <= last[1]) last[1] = Math.max(last[1], e);  // overlap → merge
  else merged.push([s, e]);                            // no overlap → add
}
```

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| ⭐ 56 | Merge Intervals | Medium | Sort + merge |
| ⭐ 57 | Insert Interval | Medium | Find position + merge |
| ⭐ 435 | Non-overlapping Intervals | Medium | Greedy, min removals |
| ⭐ 253 | Meeting Rooms II | Medium | MinHeap end times |
| 252 | Meeting Rooms | Easy | Sort + check overlap |
| 1851 | Min Interval to Include Query | Hard | Heap + sort |

### 🎯 Interview Questions
> 1. **How do you detect if two intervals overlap? What are the two non-overlapping conditions?**
>    - Two intervals `[a,b]` and `[c,d]` do NOT overlap if `b < c` (first ends before second starts) OR `d < a` (second ends before first starts). They overlap if neither condition holds: `!(b < c || d < a)` = `b >= c && d >= a`.
> 2. **Walk through the Merge Intervals algorithm (LC #56). What is the time complexity?**
>    - Sort by start: O(n log n). Iterate: if current interval's start ≤ last merged interval's end → merge (update end to max). Else → push last to result, start new. Total O(n log n) dominated by sort; O(n) merging pass.
> 3. **How do you find the minimum number of meeting rooms required (LC #253)?**
>    - Sort meetings by start. Use a MinHeap of end times. For each meeting: if heap's min end ≤ current start, pop it (room freed). Push current end. Heap size = current rooms in use. Max heap size seen = answer.
> 4. **How is "Non-overlapping Intervals" (LC #435) a greedy problem?**
>    - Sort by end time. Greedily keep the interval that ends earliest (minimises conflict with future intervals). If the next interval overlaps, remove it (count +1). The proof: keeping the earliest-ending interval leaves the most room for future intervals — a classic exchange argument.

---

## 💡 Topic 14: Greedy

### 📖 Theory
Greedy algorithms build the solution by **always making the locally optimal choice** at each step, with the hope (and proof) that local optimality leads to global optimality. Unlike DP, greedy doesn't look ahead or reconsider past choices. The challenge is **proving correctness** — the "exchange argument": assume an optimal solution differs from greedy; show you can swap greedy's choice in without making things worse, proving greedy is at least as good. If greedy works, it's always faster than DP. Sorting is the most common setup for greedy — it creates a natural order in which greedy choices are unambiguous.

### 🌍 Real-Life Analogy
Greedy is like a **hiking strategy on a foggy mountain** — at each step, always move in the direction that gains the most altitude right now (locally steepest). This works for some mountain shapes (problems) but not others. "Jump Game" (LC #55) is like deciding if you can **hop across stepping stones** — at each stone, you update the furthest stone you can reach. Kadane's algorithm (Maximum Subarray) is like a **trader deciding to carry or reset a running profit** — if carrying the current sum would make things worse (it's negative), reset to 0 and start fresh.

**Pattern**: Make the locally optimal choice at each step. Prove it leads to global optimum.
**When to use**: Scheduling, jump games, gas station. Always try greedy, then verify with example.

| # | Problem | Difficulty | Greedy Choice |
|---|---------|-----------|--------------|
| ⭐ 55 | Jump Game | Medium | Track max reachable index |
| ⭐ 45 | Jump Game II | Medium | Min jumps, expand range |
| ⭐ 134 | Gas Station | Medium | Total gain ≥ 0, reset start |
| ⭐ 763 | Partition Labels | Medium | Rightmost position of char |
| 53 | Maximum Subarray | Medium | Kadane's (reset if negative) |
| 846 | Hand of Straights | Medium | Greedy with frequency map |
| 678 | Valid Parenthesis String | Medium | Track min/max open count |
| 1899 | Merge Triplets to Form Target | Medium | Eliminate invalid triplets |

### 🎯 Interview Questions
> 1. **How do you prove a greedy algorithm is correct? What is the "exchange argument"?**
>    - Assume there's an optimal solution O that differs from greedy solution G at some step. Show that swapping O's choice with G's greedy choice at that step produces a solution that is no worse than O. By induction, G must be optimal.
> 2. **Explain "Jump Game II" (LC #45). How is it greedy and not DP?**
>    - Maintain `curEnd` (boundary of current jump) and `farthest` (max reachable from current window). Scan left to right: update `farthest = max(farthest, i + nums[i])`. When `i == curEnd`, increment jump count and set `curEnd = farthest`. Greedy because within each jump's reach, we always extend as far as possible.
> 3. **Why does "Gas Station" (LC #134) require total gas ≥ total cost for a solution to exist?**
>    - If total gas < total cost, it's impossible — you'll always run out. If total ≥ cost, exactly one valid starting point exists. Find it greedily: track running sum; when it goes negative, reset start to next station.
> 4. **What is the greedy choice in "Partition Labels" (LC #763)?**
>    - For each character, find its last occurrence in the string. Expand the current partition's end to `max(end, lastOccurrence[char])`. When current index reaches `end`, that's a partition boundary — everything before it can be in one label. This is a greedy interval-extension.

---

## ⚡ Topic 15: Bit Manipulation

### 📖 Theory
Bit manipulation operates directly on **binary representations of integers**, using CPU-level instructions that are faster than arithmetic operations. The single most important property in DSA is **XOR**: `n ^ n = 0` (any number XOR itself is 0) and `n ^ 0 = n` (XOR with 0 is identity). Combined: XOR-ing a group of numbers where every element appears twice except one leaves the unique element. The second key trick is **`n & (n-1)` removes the lowest set bit** — used to count set bits in O(number of 1-bits) instead of O(32). Bit manipulation problems often achieve O(1) space where O(n) HashSet would normally be used.

### 🌍 Real-Life Analogy
Think of a 32-bit integer like a **row of 32 light switches** on a control panel. Each switch is ON (1) or OFF (0). AND (`&`) = only keep switches ON if BOTH panels have them ON. OR (`|`) = keep ON if EITHER has it ON. XOR (`^`) = toggle: ON if exactly ONE has it ON, OFF if both the same. Shifts (`<<`, `>>`) = slide the switch pattern left or right (doubling/halving). `n & (n-1)` is like **turning off exactly the rightmost ON switch** — used to efficiently count lit switches (set bits) without checking all 32 one by one.

| # | Problem | Difficulty | Key Trick |
|---|---------|-----------|----------|
| ⭐ 136 | Single Number | Easy | XOR all elements |
| ⭐ 338 | Counting Bits | Easy | dp[i] = dp[i>>1] + (i&1) |
| ⭐ 371 | Sum of Two Integers | Medium | a^b + carry |
| 191 | Number of 1 Bits | Easy | n & (n-1) loop |
| 190 | Reverse Bits | Easy | Bit shift loop |
| 268 | Missing Number | Easy | XOR 0..n with array |
| 7 | Reverse Integer | Medium | Mod + overflow check |
| 201 | Bitwise AND of Numbers Range | Medium | Right shift until equal |

### 🎯 Interview Questions
> 1. **Why does XOR-ing all numbers in an array where every number appears twice give the unique number?**
>    - XOR is commutative and associative. `n ^ n = 0`, `n ^ 0 = n`. All pairs cancel to 0, leaving only the unpaired number: `a^b^a = b`. O(n) time, O(1) space — much better than sorting (O(n log n)) or HashSet (O(n) space). LC #136.
> 2. **How does Brian Kernighan's algorithm count set bits in O(k) where k = number of 1-bits?**
>    - `n & (n-1)` removes the lowest set bit. Loop `while (n) { count++; n &= n-1; }`. Runs exactly k times (k = number of 1-bits), not 32 times. Faster than checking every bit position.
> 3. **How do you add two integers without using `+` or `-` operators (LC #371)?**
>    - XOR gives sum without carry: `a ^ b`. AND + left shift gives the carry: `(a & b) << 1`. Repeat: new a = XOR result, new b = carry. Terminate when carry is 0. In JS: mask with `0xFFFFFFFF` to stay in 32-bit range, handle sign with `>> 0` (signed right shift).
> 4. **Explain the DP relationship in "Counting Bits" (LC #338). Why is it O(n)?**
>    - `dp[i] = dp[i >> 1] + (i & 1)`. Shifting right by 1 is dividing by 2 — a number has the same bits as its half, plus 1 if it's odd (lowest bit). All n+1 values computed in a single pass with O(1) per value = O(n) total. No need for Brian Kernighan per number.

---

# PART 3: Company-wise Frequently Asked LeetCode Problems

> Based on LeetCode company tags, Glassdoor reports, and interview experiences (2023-2026).
> ⭐ = Most frequently reported | Focus on these first for each company.

---

## 🔵 GOOGLE

> **Style**: Tough on correctness, complexity analysis. Expect follow-ups ("can you do better?").
> **Favorite topics**: Arrays, Graphs, DP, System Design discussion post-coding.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 42 | Trapping Rain Water | Hard | Two pointer |
| ⭐ 200 | Number of Islands | Medium | Graph DFS |
| ⭐ 56 | Merge Intervals | Medium | Intervals |
| ⭐ 146 | LRU Cache | Medium | Design |
| ⭐ 297 | Serialize/Deserialize Binary Tree | Hard | Tree |
| ⭐ 76 | Minimum Window Substring | Hard | Sliding window |
| ⭐ 127 | Word Ladder | Hard | BFS |
| ⭐ 31 | Next Permutation | Medium | Array |
| ⭐ 4 | Median of Two Sorted Arrays | Hard | Binary search |
| 85 | Maximal Rectangle | Hard | Stack |
| 84 | Largest Rectangle in Histogram | Hard | Monotonic stack |
| 10 | Regular Expression Matching | Hard | DP |
| 329 | Longest Increasing Path in Matrix | Hard | DFS + memo |
| 1235 | Maximum Profit in Job Scheduling | Hard | DP + BS |
| 212 | Word Search II | Hard | Trie + DFS |
| 239 | Sliding Window Maximum | Hard | Monotonic deque |
| 336 | Palindrome Pairs | Hard | Trie |

---

## 🟠 AMAZON

> **Style**: Leadership principles (LP) questions + 2 DSA rounds. Focus on optimal solutions.
> **Favorite topics**: Arrays, Trees, Graphs, Design (LRU, HashMap), Dynamic Programming.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 200 | Number of Islands | Medium | Graph BFS/DFS |
| ⭐ 146 | LRU Cache | Medium | Design |
| ⭐ 238 | Product of Array Except Self | Medium | Prefix product |
| ⭐ 121 | Best Time to Buy and Sell Stock | Easy | Sliding window |
| ⭐ 297 | Serialize/Deserialize Binary Tree | Hard | Tree |
| ⭐ 253 | Meeting Rooms II | Medium | Heap + intervals |
| ⭐ 49 | Group Anagrams | Medium | HashMap |
| ⭐ 206 | Reverse Linked List | Easy | Linked list |
| ⭐ 102 | Binary Tree Level Order Traversal | Medium | BFS tree |
| 20 | Valid Parentheses | Easy | Stack |
| 2 | Add Two Numbers | Medium | Linked list |
| 23 | Merge K Sorted Lists | Hard | Heap |
| 15 | 3Sum | Medium | Two pointer |
| 128 | Longest Consecutive Sequence | Medium | HashSet |
| 139 | Word Break | Medium | DP |
| 560 | Subarray Sum Equals K | Medium | Prefix sum |
| 987 | Vertical Order Traversal of BTree | Hard | BFS + sort |

---

## 🔵 META (FACEBOOK)

> **Style**: Fast-paced. 2 coding rounds × 2-3 problems each. Speed matters.
> **Favorite topics**: Arrays, Strings, Trees, BFS/DFS, Recursion.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 125 | Valid Palindrome | Easy | Two pointer |
| ⭐ 200 | Number of Islands | Medium | DFS |
| ⭐ 138 | Copy List with Random Pointer | Medium | HashMap + LL |
| ⭐ 23 | Merge K Sorted Lists | Hard | Heap |
| ⭐ 314 | Binary Tree Vertical Order Traversal | Medium | BFS + column map |
| ⭐ 301 | Remove Invalid Parentheses | Hard | BFS / Backtrack |
| ⭐ 282 | Expression Add Operators | Hard | Backtrack |
| ⭐ 415 | Add Strings | Easy | String simulation |
| ⭐ 227 | Basic Calculator II | Medium | Stack |
| 560 | Subarray Sum Equals K | Medium | Prefix sum |
| 286 | Walls and Gates | Medium | Multi-source BFS |
| 297 | Serialize/Deserialize Binary Tree | Hard | Tree encoding |
| 863 | All Nodes Distance K in BTree | Medium | DFS + parent map |
| 236 | LCA of Binary Tree | Medium | DFS |
| 973 | K Closest Points to Origin | Medium | Heap |
| 791 | Custom Sort String | Medium | Sorting |
| 146 | LRU Cache | Medium | Design |

---

## 🟦 MICROSOFT

> **Style**: Collaborative tone. Medium difficulty, well-defined problems.
> **Favorite topics**: Arrays, Trees, DP, Linked List, String manipulation.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 206 | Reverse Linked List | Easy | Linked list |
| ⭐ 21 | Merge Two Sorted Lists | Easy | Linked list |
| ⭐ 200 | Number of Islands | Medium | DFS |
| ⭐ 53 | Maximum Subarray | Medium | Kadane's |
| ⭐ 102 | Binary Tree Level Order Traversal | Medium | BFS |
| ⭐ 98 | Validate Binary Search Tree | Medium | DFS bounds |
| ⭐ 146 | LRU Cache | Medium | Design |
| ⭐ 297 | Serialize/Deserialize Binary Tree | Hard | Tree |
| ⭐ 15 | 3Sum | Medium | Two pointer |
| 3 | Longest Substring Without Repeating | Medium | Sliding window |
| 76 | Minimum Window Substring | Hard | Sliding window |
| 238 | Product of Array Except Self | Medium | Prefix product |
| 322 | Coin Change | Medium | DP |
| 56 | Merge Intervals | Medium | Intervals |
| 23 | Merge K Sorted Lists | Hard | Heap |
| 42 | Trapping Rain Water | Hard | Two pointer |
| 84 | Largest Rectangle in Histogram | Hard | Stack |

---

## 🍎 APPLE

> **Style**: Practical, real-world design. Focus on clean code and edge case handling.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 200 | Number of Islands | Medium | DFS |
| ⭐ 253 | Meeting Rooms II | Medium | Heap |
| ⭐ 56 | Merge Intervals | Medium | Intervals |
| ⭐ 3 | Longest Substring Without Repeating | Medium | Sliding window |
| ⭐ 146 | LRU Cache | Medium | Design |
| 15 | 3Sum | Medium | Two pointer |
| 42 | Trapping Rain Water | Hard | Two pointer |
| 297 | Serialize/Deserialize Binary Tree | Hard | Tree |
| 124 | Binary Tree Maximum Path Sum | Hard | DFS |

---

## 🎬 NETFLIX

> **Style**: System design heavy. DSA is medium complexity.
> **Favorite topics**: Design, BFS, DP.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 127 | Word Ladder | Hard | BFS |
| ⭐ 200 | Number of Islands | Medium | DFS |
| ⭐ 297 | Serialize/Deserialize Binary Tree | Hard | Tree |
| ⭐ 146 | LRU Cache | Medium | Design |
| 1 | Two Sum | Easy | HashMap |
| 56 | Merge Intervals | Medium | Intervals |

---

## 🟧 ATLASSIAN

> **Style**: Collaborative problem solving. Values clean code over clever hacks.
> **Favorite topics**: Arrays, Intervals, Strings, Trees, Graph BFS.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 56 | Merge Intervals | Medium | Intervals |
| ⭐ 200 | Number of Islands | Medium | DFS/BFS |
| ⭐ 207 | Course Schedule | Medium | Topological sort |
| ⭐ 146 | LRU Cache | Medium | Design |
| ⭐ 102 | Level Order Traversal | Medium | BFS |
| 49 | Group Anagrams | Medium | HashMap |
| 139 | Word Break | Medium | DP |
| 253 | Meeting Rooms II | Medium | Heap |

---

## 💳 RAZORPAY (India)

> **Style**: 3 rounds — DSA (medium-hard), System design, Hiring manager.
> **Favorite topics**: Arrays, HashMap, Linked List, Trees, DP.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 206 | Reverse Linked List | Easy | Linked list |
| ⭐ 146 | LRU Cache | Medium | Design |
| ⭐ 200 | Number of Islands | Medium | Graph |
| ⭐ 53 | Maximum Subarray | Medium | Kadane's |
| ⭐ 15 | 3Sum | Medium | Two pointer |
| ⭐ 56 | Merge Intervals | Medium | Intervals |
| ⭐ 21 | Merge Two Sorted Lists | Easy | Linked list |
| ⭐ 102 | Binary Tree Level Order Traversal | Medium | BFS |
| 238 | Product of Array Except Self | Medium | Prefix product |
| 3 | Longest Substring Without Repeating | Medium | Sliding window |
| 322 | Coin Change | Medium | DP |
| 198 | House Robber | Medium | DP |
| 42 | Trapping Rain Water | Hard | Two pointer |

---

## 🛒 ZEPTO / BLINKIT

> **Style**: Fast rounds, focus on efficiency. Startups focus on problem-solving speed.
> **Favorite topics**: Arrays, Strings, HashMap, Greedy, Basic Graph.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 3 | Longest Substring Without Repeating | Medium | Sliding window |
| ⭐ 206 | Reverse Linked List | Easy | LL |
| ⭐ 200 | Number of Islands | Medium | Graph |
| ⭐ 49 | Group Anagrams | Medium | HashMap |
| ⭐ 53 | Maximum Subarray | Medium | DP/Greedy |
| 21 | Merge Two Sorted Lists | Easy | Linked list |
| 15 | 3Sum | Medium | Two pointer |
| 56 | Merge Intervals | Medium | Intervals |
| 128 | Longest Consecutive Sequence | Medium | HashSet |

---

## 💰 GROWW / CRED / PHONEPE

> **Style**: Similar to Razorpay. 3-4 rounds. Medium DSA + system design.
> **Favorite topics**: Arrays, Trees, DP, Linked List, Graphs.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 200 | Number of Islands | Medium | Graph |
| ⭐ 102 | Binary Tree Level Order Traversal | Medium | BFS |
| ⭐ 146 | LRU Cache | Medium | Design |
| ⭐ 300 | Longest Increasing Subsequence | Medium | DP |
| ⭐ 206 | Reverse Linked List | Easy | LL |
| ⭐ 53 | Maximum Subarray | Medium | Greedy/DP |
| 15 | 3Sum | Medium | Two pointer |
| 56 | Merge Intervals | Medium | Intervals |
| 322 | Coin Change | Medium | DP |
| 42 | Trapping Rain Water | Hard | Two pointer |
| 23 | Merge K Sorted Lists | Hard | Heap |

---

## 🍕 SWIGGY / ZOMATO

> **Style**: Focus on product thinking + 2-3 DSA rounds. Medium difficulty.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 200 | Number of Islands | Medium | Graph |
| ⭐ 743 | Network Delay Time | Medium | Dijkstra |
| ⭐ 56 | Merge Intervals | Medium | Intervals |
| ⭐ 3 | Longest Substring Without Repeating | Medium | Sliding window |
| 206 | Reverse Linked List | Easy | LL |
| 102 | Level Order Traversal | Medium | BFS |
| 253 | Meeting Rooms II | Medium | Heap |
| 994 | Rotting Oranges | Medium | BFS |

---

## 🌐 SAP LABS / ADOBE / FRESHWORKS (MNC India)

> **Style**: Slightly easier than FAANG. Focus on clean code, edge cases, OOP.
> **Rounds**: Online test + 2-3 coding rounds + manager round.

| # | Problem | Difficulty | Topic |
|---|---------|-----------|-------|
| ⭐ 1 | Two Sum | Easy | HashMap |
| ⭐ 206 | Reverse Linked List | Easy | LL |
| ⭐ 21 | Merge Two Sorted Lists | Easy | LL |
| ⭐ 104 | Max Depth of Binary Tree | Easy | DFS |
| ⭐ 200 | Number of Islands | Medium | Graph |
| ⭐ 53 | Maximum Subarray | Medium | Kadane's |
| ⭐ 102 | Level Order Traversal | Medium | BFS |
| ⭐ 15 | 3Sum | Medium | Two pointer |
| 98 | Validate BST | Medium | DFS |
| 300 | Longest Increasing Subsequence | Medium | DP |
| 322 | Coin Change | Medium | DP |
| 56 | Merge Intervals | Medium | Intervals |

---

## 🏆 THE ULTIMATE "SOLVE THESE 50 FIRST" LIST

> If you solve only these 50 problems correctly and confidently, you can crack 80% of product company interviews.

| Priority | # | Problem | Company |
|----------|---|---------|---------|
| 🔴 P0 | 1 | Two Sum | Everywhere |
| 🔴 P0 | 200 | Number of Islands | Everywhere |
| 🔴 P0 | 206 | Reverse Linked List | Everywhere |
| 🔴 P0 | 146 | LRU Cache | Everywhere |
| 🔴 P0 | 56 | Merge Intervals | Everywhere |
| 🔴 P0 | 102 | Level Order Traversal | Everywhere |
| 🔴 P0 | 53 | Maximum Subarray | Everywhere |
| 🔴 P0 | 297 | Serialize/Deserialize BTree | FAANG |
| 🔴 P0 | 15 | 3Sum | Everywhere |
| 🔴 P0 | 42 | Trapping Rain Water | Google/MS |
| 🟠 P1 | 3 | Longest Substr Without Repeat | Everywhere |
| 🟠 P1 | 76 | Minimum Window Substring | Google/MS |
| 🟠 P1 | 49 | Group Anagrams | Amazon/Meta |
| 🟠 P1 | 207 | Course Schedule | Atlassian |
| 🟠 P1 | 238 | Product of Array Except Self | Amazon/MS |
| 🟠 P1 | 739 | Daily Temperatures | Startups |
| 🟠 P1 | 84 | Largest Rectangle in Histogram | Google/MS |
| 🟠 P1 | 124 | Binary Tree Maximum Path Sum | FAANG |
| 🟠 P1 | 128 | Longest Consecutive Sequence | Amazon |
| 🟠 P1 | 23 | Merge K Sorted Lists | Meta/Amazon |
| 🟠 P1 | 322 | Coin Change | Everywhere |
| 🟠 P1 | 300 | Longest Increasing Subsequence | Everywhere |
| 🟠 P1 | 139 | Word Break | Amazon |
| 🟠 P1 | 33 | Search in Rotated Sorted Array | Everywhere |
| 🟠 P1 | 295 | Find Median from Data Stream | Google |
| 🟠 P1 | 127 | Word Ladder | Google/Netflix |
| 🟠 P1 | 98 | Validate BST | Everywhere |
| 🟠 P1 | 236 | LCA of Binary Tree | Meta/Amazon |
| 🟠 P1 | 143 | Reorder List | Startups |
| 🟠 P1 | 973 | K Closest Points to Origin | Meta/Amazon |
| 🟡 P2 | 4 | Median of Two Sorted Arrays | Google |
| 🟡 P2 | 51 | N-Queens | Google |
| 🟡 P2 | 72 | Edit Distance | Google/Amazon |
| 🟡 P2 | 85 | Maximal Rectangle | Google |
| 🟡 P2 | 212 | Word Search II | Google |
| 🟡 P2 | 312 | Burst Balloons | Google |
| 🟡 P2 | 10 | Regular Expression Matching | Google |
| 🟡 P2 | 239 | Sliding Window Maximum | Google |
| 🟡 P2 | 329 | Longest Increasing Path Matrix | Google |
| 🟡 P2 | 743 | Network Delay Time | Swiggy |
| 🟡 P2 | 787 | Cheapest Flights K Stops | Startups |
| 🟡 P2 | 1143 | Longest Common Subsequence | Amazon |
| 🟡 P2 | 416 | Partition Equal Subset Sum | Amazon |
| 🟡 P2 | 25 | Reverse Nodes in K-Group | Amazon |
| 🟡 P2 | 287 | Find the Duplicate Number | Startups |
| 🟡 P2 | 621 | Task Scheduler | Amazon |
| 🟡 P2 | 46 | Permutations | Everywhere |
| 🟡 P2 | 78 | Subsets | Everywhere |
| 🟡 P2 | 131 | Palindrome Partitioning | Everywhere |
| 🟡 P2 | 208 | Implement Trie | Google/Amazon |

---

## 📊 Difficulty Distribution Target

| Phase | Easy | Medium | Hard | Total |
|-------|------|--------|------|-------|
| Month 1-2 | 25 | 30 | 0 | 55 |
| Month 3 | 10 | 40 | 5 | 55 |
| Month 4-5 | 5 | 25 | 15 | 45 |
| **Total** | **40** | **95** | **20** | **155** |

> Hard problems are solved last — only after patterns are solid. Hard = Medium pattern + complexity.

---

## 🎯 Interview Day Cheat Sheet

```
Step 1: UNDERSTAND    → Repeat problem in own words. Ask 2-3 clarifying questions.
Step 2: EXAMPLES      → Walk through 2 examples (including edge cases).
Step 3: BRUTE FORCE   → State O(n²) or obvious solution first. Don't code yet.
Step 4: OPTIMIZE      → "Can I do better?" Identify bottleneck. State O(n log n) or O(n).
Step 5: CODE          → Write clean, readable code. Name variables well.
Step 6: TEST          → Trace through your example. Find bugs before they do.
Step 7: COMPLEXITY    → State time and space complexity. Explain the "why".
Step 8: EDGE CASES    → Empty input, single element, all same, negatives, overflow.
```

> ⚡ **Golden rule**: A suboptimal working solution beats an optimal broken solution — always.

---

*Guide version: April 2026 | Language: JavaScript | Target: SDE-2 Indian Product Companies*


