# Vue.js Calculator App

A simple calculator built with Vue.js. This README explains what Vue is, how it compares to React, and how this app actually works under the hood — written for anyone, not just developers.
------
## App Architecture

![App Architecture](./Architecture.png)

## Vue.js vs React

![Vue vs React](./react vs vue js.png)

---

## What is Vue.js?

Think of a webpage like a LEGO set. HTML gives you the bricks, CSS paints them, and JavaScript makes them move. But as your page gets bigger, managing all those moving pieces by hand becomes a mess.

Vue.js is a JavaScript framework — a set of tools and rules that helps you build interactive web pages in an organised way. Instead of manually updating the page every time something changes, Vue watches your data and automatically updates whatever is on screen. You just change the data, Vue handles the rest.

---

## Vue vs React — What's the Difference?

Both Vue and React solve the same problem: building interactive UIs without losing your mind. But they feel quite different to work with.

| | Vue | React |
|---|---|---|
| Made by | Evan You (open source community) | Meta (Facebook) |
| Learning curve | Gentler — feels closer to plain HTML/CSS/JS | Steeper — requires learning JSX syntax |
| File structure | One `.vue` file holds HTML, JS, and CSS together | Separate files, or JSX mixes HTML into JS |
| Styling | CSS is scoped to the component by default | Requires extra setup (CSS modules, styled-components, etc.) |
| Data binding | Two-way by default with `v-model` | One-way by default, more manual wiring |

### The simplest analogy

Imagine you're building a to-do list app.

- In **React**, you write your HTML inside JavaScript (called JSX). It looks a bit odd at first — like `<div className="box">` inside a JS function.
- In **Vue**, you write a `.vue` file that has three clearly separated sections: `<template>` for HTML, `<script>` for logic, and `<style>` for CSS. It feels more like a normal webpage file.

Neither is better — React has a larger ecosystem and is more popular in big companies. Vue is often easier to pick up and great for small-to-medium projects.

---

## How This Calculator App is Structured

```
calculator-app/
├── src/
│   ├── App.vue               ← The root of the app
│   └── components/
│       └── Calculator.vue    ← The entire calculator lives here
├── public/
│   └── index.html            ← The single HTML page Vue mounts into
└── package.json              ← Project config and dependencies
```

### `index.html` — The Shell

This is the only real HTML file in the project. It has a single empty `<div id="app">`. Vue takes over that div and renders everything inside it. You never touch this file directly.

### `App.vue` — The Root Component

This is the starting point Vue loads. It imports the `Calculator` component and places it on screen. Think of it as the frame of a picture — it holds everything together but doesn't do much on its own.

### `Calculator.vue` — Where Everything Happens

This is the heart of the app. It's a single file component with three sections:

**`<template>`** — the HTML layout

This defines what you see: the display area at the top and the grid of buttons below. Each button has a `@click` handler that calls a method when pressed. For example:

```html
<button @click="append('7')">7</button>
```

When you click 7, it calls the `append` method with the value `'7'`.

**`<script>`** — the logic

This is where the calculator's brain lives. It has two pieces of data:

- `expression` — the string being built as you press buttons, e.g. `"9+3"`
- `result` — the live preview shown in smaller text below the expression

And four methods:

- `append(value)` — adds a number or operator to the expression. It also prevents two operators in a row (so pressing `+` then `-` replaces the `+` with `-`). After each append it calls `previewResult()` to show a live answer.
- `clear()` — resets everything back to blank.
- `toggleSign()` — flips the expression between positive and negative by adding or removing a `-` at the start.
- `previewResult()` — quietly evaluates the current expression and shows the answer in grey below. If the expression is incomplete (like `"9+"`), it just shows nothing.
- `calculate()` — called when you press `=`. Evaluates the full expression, replaces the display with the final answer, and clears the preview.

**`<style scoped>`** — the CSS

The `scoped` keyword means these styles only apply to this component. They won't accidentally affect anything else in the app. The layout uses CSS Grid with 4 equal columns — that's what keeps the buttons aligned in rows. The `0` button spans 2 columns and uses a pill shape instead of a circle.

---

## How the Live Preview Works

As you type `9 + 3`, Vue is watching the `expression` variable. Every time it changes, `previewResult()` runs and tries to evaluate the expression using JavaScript's `Function()`. If it gets a valid number back, it updates `result` to show `= 12` in grey. The moment you press `=`, that answer becomes the new expression and the preview clears.

---

## Running the App

```bash
npm install
npm run serve
```

Open `http://localhost:8080` in your browser.

## Building for Production

```bash
npm run build
```

This creates a `dist/` folder with optimised files ready to deploy anywhere.


---

## Testing the Build with Live Server

After running `npm run build`, a `dist/` folder is created. You can preview it directly in your browser using the **Live Server** extension in VS Code — no need to deploy anywhere.

Just right-click `dist/index.html` in the file explorer and choose **"Open with Live Server"**.

### Why the page might show up blank

By default, Vue builds the app assuming it will be hosted at the **root of a web server** — like `https://mysite.com/`. It writes asset paths like `/js/app.js`, starting with a `/`.

When you open the file locally with Live Server, the browser reads it as a file on your computer, not a hosted website. That leading `/` confuses it — it looks for the JS and CSS files at the root of your entire drive instead of inside the `dist/` folder, and finds nothing. The page loads blank.

### The fix — `publicPath: './'`

In `vue.config.js`:

```js
const { defineConfig } = require('@vue/cli-service')
module.exports = defineConfig({
  publicPath: './'
})
```

Changing `publicPath` to `'./'` tells Vue: "write all asset paths relative to wherever this HTML file sits." So instead of `/js/app.js`, it writes `./js/app.js`.

Think of it like giving someone directions. `/js/app.js` is like saying "go to the front door of the building" — which only makes sense if you know which building. `./js/app.js` is like saying "it's right next to you, in the same folder" — which works no matter where you are.

After adding this, rebuild the app:

```bash
npm run build
```

Now open `dist/index.html` with Live Server and everything loads correctly.
