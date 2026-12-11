# NOTES — S10 Tokens and dark mode

## Intent
This page should be a checklist that my family uses at night to check off bedtime stories that we've read. We read one story a night and I check off the story when I turn the lights off. So, the page needs to use design tokens for colors and size so that it can switch to dark mode for when I read! The room is dark so this should support dark mode. 

## Prediction
I predict that my page will use the :root tag to define properties that will then be used throughout the page. That will make those elements inherit everything even when the mode switches. It will also use prefers-color-scheme to make new values for the darkmode preferences.

## What is used
My page uses tokens for every color and named them by their job such as the text color or spacing. The dark mode used @media (prefers-color-scheme: dark) which is what I was referring to in my prediction but I didn't call it that whole line. That changed the color tokens and then it used color-scheme to change the other elements like checkboxes and any scrollbards.

## AI use
I used copilot for the page build in this spark. I asked it to read my intent and then build the directory for the project. I pasted in the done list and then we made a plan to complete the assignment. It reminded me to fill in my prediction, so I did that and then it built the page for me to review.

## Accepted / changed / rejected
I kept the layout, the dark mode colors, and the way the checklist looked. For example when it gets checked off, the text is crossed out and the row fades a little bit to look muted. Something that I did change was the stories in the list. They were generic so I changed them to some of my favorites. I also requested to add a small note about what each story is.

## Dig deeper
I looked up `:has()` (https://developer.mozilla.org/en-US/docs/Web/CSS/:has) and I learned that it styles a parent element based on what is inside of it. So on my page, it is used to style an item once it is checked off with a tick inside of the checkbox! In my code the line that does that is li:has(:checked). This is cool because I read that before this function existed that took JavaScript to do.

## Open questions

