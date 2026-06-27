# Frontend Mentor - Order Summary Card

This is a responsive solution to the [Order summary card challenge](https://www.frontendmentor.io/challenges/order-summary-component-QlPmajDUj) on Frontend Mentor.

## Overview

Users can:

- View the order summary card on mobile and desktop screens
- See hover and focus states for all interactive elements

## Built With

- Semantic HTML5
- CSS custom properties
- CSS Grid
- Flexbox
- Mobile-first responsive styles
- Red Hat Display from Google Fonts

## Project Structure

```text
.
├── design/
├── images/
├── index.html
├── styles.css
├── style-guide.md
└── README.md
```

## What I Learned

This project focuses on turning a static design into a polished, responsive component. The main layout uses a centered grid container, while the plan summary row uses CSS Grid so the icon, text, and change link stay aligned across screen sizes.

```css
.plan {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto;
  align-items: center;
}
```

## Author

- Coded by Neuro Whirl
