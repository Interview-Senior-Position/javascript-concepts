# Dates in JavaScript

The Date object for handling dates and times.

## Creating Dates

```javascript
// Current date/time
const now = new Date();

// From timestamp (ms since Jan 1, 1970)
const date1 = new Date(1704067200000);

// From date string
const date2 = new Date("2024-01-01");
const date3 = new Date("2024-01-15T10:30:00Z");

// From components (year, monthIndex, day, hours, minutes, seconds)
const date4 = new Date(2024, 0, 15);  // Jan 15, 2024 (month 0-indexed)
const date5 = new Date(2024, 0, 15, 10, 30, 0);
```

## Methods

```javascript
const date = new Date();

date.getFullYear();   // 2024
date.getMonth();      // 0-11 (January = 0)
date.getDate();       // Day of month 1-31
date.getDay();        // Day of week 0-6 (Sunday = 0)
date.getHours();
date.getMinutes();
date.getSeconds();
date.getMilliseconds();

// UTC versions
date.getUTCFullYear();
date.getUTCHours();

// Timestamp
date.getTime();       // Milliseconds since epoch
Date.now();           // Current timestamp
```

## Formatting

```javascript
const date = new Date();
date.toString();      // "Mon Jan 15 2024 10:30:00 GMT+0000"
date.toISOString();   // "2024-01-15T10:30:00.000Z"
date.toDateString();  // "Mon Jan 15 2024"
date.toLocaleDateString();  // Locale-specific
date.toLocaleTimeString();
```

## Date Arithmetic

```javascript
const date = new Date();
date.setDate(date.getDate() + 7);  // Add 7 days

const diff = new Date() - date;   // Difference in ms
const days = diff / (1000 * 60 * 60 * 24);
```

---
**←** [Previous: JSON](02-json.md) | [Index](../README.md) | [Next: DOM Basics →](04-dom-basics.md)
