# Frontend Mentor - 3-column preview card component solution

This is a solution to the [3-column preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![Design screenshot](https://github.com/TheCoder-Rahul/fontend_mentor_3_column_preview_card/blob/main/project_screenshot.png)

### Links

- 👉 [Solution URL](https://github.com/TheCoder-Rahul/fontend_mentor_3_column_preview_card.git)
- 👉 [Live Site URL](https://thecoder-rahul.github.io/fontend_mentor_3_column_preview_card/)

## My process

### Built with

- 👉 **Markup:** Semantic HTML5 for better accessibility and SEO.
- 👉 **Styling:** CSS3 with Custom Properties (variables) for a maintainable color scheme, font-properties, and different sizes.
- 👉 **Layout:** Flexbox for centering the card and managing the internal alignment.
- 👉 **Workflow:** Mobile-first approach and Responsive Design using Media Queries.

### What I learned

Check the code snippets attached below:

```html
<main class="container">
  <article class="sedans">
    <img src="./images/icon-sedans.svg" alt="Car Type Sedans Icon">
    <h1>Sedans</h1>
    <p>Choose a sedan for its affordability and excellent fuel economy. Ideal for cruising in the city or on your next road trip.</p>
    <button type="button" class="btn">Learn More</button>
  </article>
  <article class="suvs">
    <img src="./images/icon-suvs.svg" alt="Car Type SUVs Icon">
    <h1>SUVs</h1>
    <p>Take an SUV for its spacious interior, power, and versatility. Perfect for your next family vacation and off-road adventures.</p>
    <button type="button" class="btn">Learn More</button>
  </article>
  <article class="luxury">
    <img src="./images/icon-luxury.svg" alt="Car Type Luxury Icon">
    <h1>Luxury</h1>
    <p>Cruise in the best car brands without the bloated prices. Enjoy the enhanced comfort of a luxury rental and arrive in style.</p>
    <button type="button" class="btn">Learn More</button>
  </article>
</main>
```
```css
*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
:root {
  --gold-500: hsl(31, 77%, 52%);
  --cyan-800: hsl(184, 100%, 22%);
  --green-950: hsl(179, 100%, 13%);
  --white: hsla(0, 0%, 100%, 0.75); /* paragraphs */
  --gray-100: hsl(0, 0%, 95%); /* background, headings, buttons */
  --body-font: "Lexend Deca", sans-serif;
  --head-font: "Big Shoulders", sans-serif;
}
body {
  display: flex;
  min-height: 100dvh;
  align-items: center;
  font-size: 0.9375rem;
  flex-direction: column;
  justify-content: center;
  font-family: var(--body-font);
  background-color: var(--gray-100);
}
h1 {
  font-size: 2.25rem;
  color: var(--gray-100);
  text-transform: uppercase;
  font-family: var(--head-font);
}
button {
  cursor: pointer;
  padding: 1rem 2rem;
  border-radius: 5rem;
  border-style: solid;
  border-color: transparent;
  font-family: var(--body-font);
  background-color: var(--gray-100);
}
.container {
  display: flex;
  overflow: hidden;
  margin: 5rem auto;
  border-radius: 0.5rem;
  flex-direction: column;
  width: min(56.25rem, 85%);
}
article {
  gap: 1.5rem;
  display: flex;
  padding: 2.75rem;
  line-height: 1.5;
  color: var(--white);
  flex-direction: column;
  align-items: flex-start;
}
article.sedans {
  background-color: var(--gold-500);
}
article.sedans .btn {
  color: var(--gold-500);
}
article.sedans .btn:hover, article.sedans .btn:focus, article.sedans .btn:active {
  color: var(--gray-100);
  background-color: transparent;
  border-color: var(--gray-100);
}
article.suvs {
  background-color: var(--cyan-800);
}
article.suvs .btn {
  color: var(--cyan-800);
}
article.suvs .btn:hover, article.suvs .btn:focus, article.suvs .btn:active {
  color: var(--gray-100);
  background-color: transparent;
  border-color: var(--gray-100);
}
article.luxury {
  background-color: var(--green-950);
}
article.luxury .btn {
  color: var(--green-950);
}
article.luxury .btn:hover, article.luxury .btn:focus, article.luxury .btn:active {
  color: var(--gray-100);
  background-color: transparent;
  border-color: var(--gray-100);
}

.attribution { font-size: 0.6875rem; text-align: center; }
.attribution a { color: hsl(228, 45%, 44%); }

@media (min-width: 768px) {
  .container {
    margin: auto;
    flex-direction: row;
  }
  article {
    gap: 2rem
  }
  article .btn {
    margin-top: 3rem;
  }
}
```

## Author

- 👉 GitHub - [TheCoder-Rahul](https://github.com/TheCoder-Rahul)
- 👉 Frontend Mentor - [@TheCoder-Rahul](https://www.frontendmentor.io/profile/TheCoder-Rahul)
- 👉 LinkedIn - [@Rahul Kumar](https://www.linkedin.com/in/rahul-the-developer/)