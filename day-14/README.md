# Day 14 - CSS Positioning

## Live Site
https://mikky2xl.github.io/day-14/

## What I Built
A long scrolling page with a sticky navbar, sections for About, Skills, Projects and Contact, a NEW badge on a card, overlapping boxes, and a fixed back-to-top button.

## The 5 Position Values
- static: the default. Elements follow the normal page flow and top/left have no effect.
- relative: moves an element from its normal place using top and left, but its original space is still reserved. I used this on the blue practice box.
- absolute: removes the element from the normal flow and positions it against its nearest positioned parent. I used this for the NEW badge.
- fixed: positions against the browser window, so it stays visible while scrolling. I used this for the back-to-top button.
- sticky: behaves like static until it reaches a set point, then sticks. I used this for the navbar with top: 0.

## Why The Badge Needs A Relative Parent
An absolutely positioned element looks for the nearest ancestor that has a position value other than static. My card has position: relative, so the badge with top: 12px and right: 12px sits at the top right corner of the card. Without position: relative on the card, the badge would position against the whole page instead.

## Overlap Problem I Solved
In the Projects section, Box 1 and Box 2 overlap on purpose. At first it was not clear which box should appear in front. I solved it with z-index: Box 1 has z-index: 1 and Box 2 has z-index: 2, so Box 2 appears on top. I also gave the navbar and back-to-top button z-index: 100 so they always stay above the page content while scrolling.

## What I Learned
Sticky is best for navbars, fixed is best for buttons that must always be visible, and absolute only works as expected when its parent is relative.
