# Day 13 - The Box Model and Display

## Live Site
https://mikky2xl.github.io/day-13/

## What I Built
A profile card with my photo, name, role, short bio, and social links. I also added a second section below the card to practise spacing.

## Box Model
- Content: the text and photo inside the card
- Padding: 24px space inside the card, between the content and the border
- Border: 2px solid blue border around the card
- Margin: space outside the card. I used `margin: 0 auto` to centre it

## Width Calculation
My card uses:
- width: 320px
- padding: 24px left + 24px right = 48px
- border: 2px left + 2px right = 4px

Without box-sizing, total width = 320 + 48 + 4 = 372px.

With `box-sizing: border-box`, the padding and border are included inside the 320px, so the total width stays 320px. This makes layouts easier to control.

## Display Experiments
- The links are normally inline, so padding and margin do not work properly on them.
- I changed them to `display: inline-block`, so they sit side by side but accept padding and margin like buttons.
- I added a paragraph with `display: none`, so it is completely hidden and takes no space on the page.

## What I Learned
Every element is a box made of content, padding, border, and margin. Using `box-sizing: border-box` on all elements prevents padding and borders from making elements wider than expected.
