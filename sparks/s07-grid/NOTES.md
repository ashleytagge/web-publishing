# NOTES — S07 · Grid layout

## Intent
This page is about vendors at the provo farmers market. Next to the group of vendors it should show the farmers market hours and location, such as the address and name of the park or field it's in. This page is for people who are choosing between vendors. This content will be on a new page where this infomation sits next to the vendor cards.

Prediction: I think that it will use grid-template-columns for to arrange the cards with the vendors on them. I think it will also use grid template areas to lay out the headers and footers.

What it used: It did use grid-template-area to define the different areas that it made. It layed out the header, footer, aside, and main area for the cards to go in and then assigned elements to each part of that grid. Something it used that I didn't mention was repeat(). It used repeat(autofit, minmax()) to put the cards next to eachothter in the available space.

## AI use
I used copilot to create my webpage for this spark. I created the folder and notes.md and added my intent and prediction. then i copied in the to do list and worked through each step with the ai, reviewing working and making decisions. I used copilot to create color palettes and asked it to create drawings on my site. I did all of the accessibility and responsiveness checking in my own browser.

## Accepted / changed / rejected
I accepted the plan and the inital site it created. But I didn't like the theme because it looked like Christmas and that didn't match my theme. I changed the design with this prompt 'I think it would be cute if it was super light yellow with little dashed line bubble bee trails winding around the backgorund behind the grid. you can add soem bumble bees to it too using image genteration. then make the colors and theme of the rest of the site match that vibe.' Copilot suggested not using image generation and instead use CSS for the drawings and I accepted that suggestions.

## Dig deeper
One thing I looked up (https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/minmax) was the minmax() css function because when I was looking through what ai actually used, that was one function I didn't recognize as well as the others like the repeat(). I learned that minmax() defines a min size that an element is equal to or greater than, and a max size that an element is equal to or less than. I think my confusion here was that I was wondering what this function applies to, and how it applies. After reading the MDN page it's purpose is clear but I'm still wondering how to use that function myself if I were to go and write that code. *I'm reviewing the styles sheet* Okay, after looking through the styles sheet again I can see that the minmax is applied to the vendor grid. specifically it is used inside of the repeat function so that the grid is flexible and not static. The columns can resize and rearrange as needed.

## Open questions
I don't totally understand is how autofit decides how many columns to add. All I know is that it does do that.