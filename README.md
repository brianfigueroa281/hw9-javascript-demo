# Homework 9: JavaScript Built-In Objects — JavaScript Mini Demo

COMP 484

## Live Site (GitHub Pages)

[https://brianfigueroa281.github.io/hw9-javascript-demo/](https://brianfigueroa281.github.io/hw9-javascript-demo/)

**Repository:** [https://github.com/brianfigueroa281/hw9-javascript-demo](https://github.com/brianfigueroa281/hw9-javascript-demo)

## Screenshot

![Screenshot of the finished JavaScript Mini Demo page](screenshot.png)

Path: `screenshot.png`

## Built-In Objects and Methods Used

**Date object**
- `new Date()`
- `getMonth()`, `getDate()`, `getFullYear()`

**Number object**
- `Number()`
- `Number.isNaN()`
- `Number.isInteger()`
- `Number.parseFloat()`
- `toFixed()`
- `toLocaleString()`

**String**
- `String()`
- `padStart()`

**Document (DOM)**
- `document.getElementById()`
- `textContent`, `innerHTML`

## Extra Credit

Added light CSS styling (`style.css`) so each section displays as a separate card.

## Reflection

The easiest parts were the date display and the number conversions, because once I knew which methods to use, each step was simple and the output was easy to check on the page. The hardest part was the math section, since I had to plan the price calculator, keep the tax and shipping logic straight, and make sure every dollar amount showed two decimals with `toFixed(2)`. I learned that the `Date` object's `getMonth()` starts at 0, so I had to add 1, and that `padStart()` keeps the month and day at two digits. I learned that `Number()` turns a word like "hello" into `NaN`, and that `Number.isNaN()` and `Number.isInteger()` let me check the result before deciding what message to show. I also learned that `getElementById()` with `textContent` or `innerHTML` puts results right on the page, which is much more useful than only logging them to the console.

## Sources

- MDN Web Docs — Date, Number, and String.prototype.padStart reference pages
