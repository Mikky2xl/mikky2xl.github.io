# Day 11 - Who Wins? Specificity, Cascade and Inheritance

Live site: https://mikky2xl.github.io/day-11/

## Answers

1. Prediction: Red. ID #title wins over class .heading and element h1.
2. Changing order did not change winner. Specificity beats order.
3. Tie-breaker: Orange .heading beats green .heading because later wins when specificity is equal, but red ID still beats both.
4. Inline style color: orange wins over ID. Inline specificity is 1,0,0,0.
5. h1 color: purple !important wins over inline, then I deleted it.
6. Inheritance: Paragraph inherited brown color and Arial font from body because color and font-family are inherited. Border is not inherited, so only body got the border.
7. DevTools: Crossed-out colours in Styles pane are the losing rules.

## Specificity
- Inline style: 1,0,0,0
- #title ID: 0,1,0,0
- .heading class: 0,0,1,0
- h1 element: 0,0,0,1
- body element: 0,0,0,1
