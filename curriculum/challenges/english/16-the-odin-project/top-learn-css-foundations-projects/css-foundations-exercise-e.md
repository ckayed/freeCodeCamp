---
id: 63ee3ff8381756f9716727f3
title: CSS Foundations Exercise E
challengeType: 14
dashedName: css-foundations-exercise-e
---

# --description--

Understanding how combinators work can become a lot easier when you start playing around with them and see what exactly is affected by them versus what isn't.

The goal of this exercise is to apply styles to elements that are descendants of another element, while leaving elements that aren't descendants of that element unstyled.

1. You should see a `yellow` background for `p` elements that are descendants of the `div` element.
1. You should see a text color of `red` for elements that are descendants of the `div` element.
1. You should see a font size of `20px` for elements that are descendants of the `div` element.
1. You should center align text for elements that are descendants of the `div` element.

# --hints--

You should have a background color of `yellow` on your descendants.
 
```js

const el = document.querySelector('.container .text');
const style = window.getComputedStyle(el);
assert.equal(style.backgroundColor, 'yellow');

```

You should have a text color of `red` on your descendants.

```js

const el = document.querySelector('.container .text');
const style = window.getComputedStyle(el);
assert.equal(style.color, 'red');

```

You should have a font size of `20px` on your descendants.

```js

const el = document.querySelector('.container .text');
const style = window.getComputedStyle(el);
assert.equal(style.fontSize, '20px');

```

You should center align the text on your descendants.

```js

const el = document.querySelector('.container .text');
const style = window.getComputedStyle(el);
assert.equal(style.textAlign, 'center');

```

# --seed--

## --seed-contents--

```css
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Descendant Combinator</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <div class="container">
      <p class="text">This should be styled.</p>
    </div>
    <p class="text">This should be unstyled.</p>
    <p class="text">This should be unstyled.</p>
    <div class="container">
      <p class="text">This should be styled.</p>
      <p class="text">This should be styled.</p>
    </div>
  </body>
</html>
```

# --solutions--

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Descendant Combinator</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <div class="container">
      <p class="text">This should be styled.</p>
    </div>
    <p class="text">This should be unstyled.</p>
    <p class="text">This should be unstyled.</p>
    <div class="container">
      <p class="text">This should be styled.</p>
      <p class="text">This should be styled.</p>
    </div>
  </body>
</html>
```

```css
.container .text {
  background-color: yellow;
  color: red;
  font-size: 20px;
  text-align: center;
}
```
