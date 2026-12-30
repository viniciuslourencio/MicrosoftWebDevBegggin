# JavaScript, Step by Step

JavaScript is a language people use to give computers instructions. You can learn it one small step at a time. This guide explains what JavaScript does, how to read a few common instructions, and where people use it.

## What is JavaScript?

A computer is very good at following instructions, but it needs those instructions in a language it can understand. JavaScript is one such language. People write JavaScript code, and a browser or another JavaScript program follows it.

On a website, three tools often work together:

- **HTML** puts things on the page, like headings, pictures, and buttons. Think of it as the pieces of a toy house.
- **CSS** changes how those things look, such as their colors and sizes. Think of it as the paint and decorations.
- **JavaScript** tells the page what to do, such as what happens when someone clicks a button. Think of it as making the toy house come alive.

JavaScript can also run outside a browser, for example on a web server with [Node.js](https://nodejs.org/). People use it to build interactive websites, browser games, web applications, and developer tools.

## Step 1: Give the computer one instruction

Try this in a browser's JavaScript console:

```javascript
console.log("Hello, world!");
```

The computer displays `Hello, world!`. Here is what each part means:

- `console` is a place for messages that help people understand what a program is doing.
- `.` means to use something that belongs to `console`.
- `log` is the name of the message tool.
- `("Hello, world!")` gives that tool the message to display. The quotation marks show that these words are text.
- `;` marks the end of the instruction. JavaScript can often figure this out without a semicolon, but you will see semicolons in many examples.

The computer follows the instructions in order, from top to bottom.

## Step 2: Give information a name

A program often needs to remember information. A named place for information is called a **variable**:

```javascript
const playerName = "Mia";
let stars = 0;

console.log(playerName);
console.log(stars);
```

- `const` creates a name for information that should not be replaced with a different value later.
- `let` creates a name for information that may change. The number of `stars` can go up as a player wins.
- `playerName` and `stars` are the names we chose.
- `=` puts the value on the right into the named place on the left.
- `"Mia"` is text. `0` is a number.

JavaScript also understands values like `true` and `false`, which help a program answer yes-or-no questions. Text, numbers, and yes-or-no values are examples of **data types**.

## Step 3: Ask a question and choose what to do

Programs can make choices with `if` and `else`:

```javascript
if (stars >= 3) {
  console.log("You won a prize!");
} else {
  console.log("Keep collecting stars!");
}
```

Read it like this: “If the number of stars is at least 3, show the prize message. Otherwise, show the other message.”

- `if` starts a question.
- `(stars >= 3)` asks whether `stars` is greater than or equal to `3`.
- `{` and `}` hold the instructions for each choice.
- `else` means “if the question was not true.”

## Step 4: Repeat an instruction

Sometimes a program needs to do the same thing more than once. A **loop** can repeat an instruction:

```javascript
for (let count = 0; count < 3; count = count + 1) {
  console.log("⭐");
}
```

This displays three stars. The loop starts `count` at `0`, checks whether `count` is less than `3`, and adds `1` after each repeat. When `count` reaches `3`, the loop stops.

## Step 5: Save instructions to use again

A **function** is a named group of instructions. You can use it whenever you need that job done:

```javascript
function sayHello(name) {
  return `Hello, ${name}!`;
}

console.log(sayHello("Mia"));
```

- `function` starts a new function, and `sayHello` is its name.
- `name` is information the function receives. The value `"Mia"` is given when we use the function.
- `return` sends a result back.
- Backticks let us place the value of `name` inside the message. `${name}` is the placeholder where that value goes.

The result is `Hello, Mia!`. You can call `sayHello` with a different name to get a different message.

## Step 6: Make a web page respond

JavaScript can listen for something a person does, like clicking a button. This small web page shows an alert when its button is clicked:

```html
<button id="hello-button">Say hello</button>
<script>
  const button = document.querySelector("#hello-button");

  button.addEventListener("click", () => {
    alert("Hello!");
  });
</script>
```

The `<button>` is the HTML button. The `<script>` section contains JavaScript:

1. `document.querySelector("#hello-button")` finds the button with that ID. The `#` means “look for an ID.”
2. `addEventListener("click", ...)` tells JavaScript to wait for a click. `"click"` is the action to listen for.
3. `() => { ... }` holds the instructions to run when the click happens. The empty `()` means no extra information is needed for this action.
4. `alert("Hello!")` shows a small message.

This is one way JavaScript, HTML, and a person using a website work together.

## Where is JavaScript used?

JavaScript can help people:

- make menus open and buttons respond on websites;
- create browser games and quizzes;
- check information entered into a form;
- update part of a page without reloading all of it;
- build web servers and tools with environments such as Node.js.

JavaScript is not the same as HTML or CSS: each has a different job, and they can work together.

## If something goes wrong

An error is a clue that the computer could not follow an instruction. Check that names use the same capital letters everywhere, text has matching quotation marks, and each opening `(`, `{`, or `"` has a matching closing one. Try one small change at a time and read the message in the browser console.

## Try it yourself

1. Change `"Mia"` to your name and run the greeting again.
2. Change `stars` to `3` or more. Which message does the program show?
3. Change `count < 3` to `count < 5`. How many stars appear?
4. Change the button message from `"Hello!"` to something fun.

When you are ready to learn more, continue with [Variables and Data Types](../1-data-types/README.md), [Functions and Methods](../2-functions-methods/README.md), [Making Decisions](../3-making-decisions/README.md), and [Arrays and Loops](../4-arrays-loops/README.md).
