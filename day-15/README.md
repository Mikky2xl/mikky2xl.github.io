# Day 15 - Flexbox

## Live Site
https://mikky2xl.github.io/day-15/

## What I Built
A Flexbox navbar with logo left and links right, a hero section centered both horizontally and vertically, a practice area with row and column containers, and a services section with 3 equal cards that wrap on small screens.

## Main Axis vs Cross Axis
In Flexbox, the main axis is the direction the items are laid out, and the cross axis is perpendicular to it.
- With flex-direction: row (the default), the main axis is horizontal and the cross axis is vertical.
- With flex-direction: column, the main axis becomes vertical and the cross axis becomes horizontal.
This is why justify-content and align-items appear to swap directions when I change flex-direction to column.

## justify-content vs align-items
- justify-content controls alignment along the main axis. I used space-between in the navbar and practice boxes, and center in the hero.
- align-items controls alignment along the cross axis. I used center in the navbar, hero, and practice containers to vertically center items.

## How I Centered The Hero Both Ways
I made the hero a flex container and used:
- display: flex
- justify-content: center
- align-items: center
- min-height: 80vh
This centers the content horizontally and vertically without margins or positioning.

## Services Cards
The services container uses display: flex, flex-wrap: wrap, and gap: 20px. Each card uses flex: 1 and min-width: 220px, so the 3 cards share the space equally on a wide screen and wrap onto the next line on a small screen.

## What I Learned
Flexbox is for one-dimensional layouts, either a row or a column. Once I understood the main axis and cross axis, centering and spacing became much easier.
