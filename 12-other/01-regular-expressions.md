# Regular Expressions in JavaScript

Pattern matching for strings using the RegExp object.

## Creating RegExp

```javascript
// Literal
const regex1 = /pattern/;

// Constructor
const regex2 = new RegExp("pattern");

// With flags
const regex3 = /pattern/gi;  // g=global, i=ignoreCase, m=multiline
```

## Testing & Matching

```javascript
const str = "Hello World";

// test - returns boolean
/hello/i.test(str);  // true
/world/.test(str);   // true

// match
str.match(/o/g);     // ["o", "o"]
str.match(/o/);      // ["o", index: 4, ...]

// search - returns index
str.search(/world/i);  // 6

// replace
str.replace(/world/i, "JavaScript");  // "Hello JavaScript"
str.replace(/o/g, "0");               // "Hell0 W0rld"
```

## Metacharacters

```javascript
// . - any character
/c.t/.test("cat");  // true

// \d - digit, \w - word char, \s - whitespace
/\d+/.test("123");   // true
/\w+/.test("abc");   // true

// ^ - start, $ - end
/^Hello/.test("Hello World");  // true
/World$/.test("Hello World"); // true

// * - 0+, + - 1+, ? - 0 or 1
/a*/.test("");   // true
/a+/.test("aa"); // true
/a?/.test("");   // true

// [] - character class
/[aeiou]/;  // Any vowel
/[0-9]/;    // Any digit
/[^0-9]/;   // Not a digit
```

## Capturing Groups

```javascript
const str = "John Doe, 30";
const match = str.match(/(\w+)\s+(\w+),\s+(\d+)/);
// match[1] = "John", match[2] = "Doe", match[3] = "30"

// Replace with groups
"2024-01-15".replace(/(\d{4})-(\d{2})-(\d{2})/, "$3/$2/$1");
// "15/01/2024"
```

## RegExp Methods

```javascript
const regex = /test/g;
const str = "test test test";

regex.exec(str);  // { 0: "test", index: 0 }
regex.exec(str);  // { 0: "test", index: 5 } (with g flag)
```

---
**←** [Previous: IIFE](../11-advanced/06-iife.md) | [Index](../README.md) | [Next: JSON →](02-json.md)
