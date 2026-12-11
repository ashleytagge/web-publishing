# NOTES — P04 Responsive + Forms

## Intent
This is a form for the users to suggest a cartoon to enter into a Saturday morning cartoon archive. This page should be mobile friendly because most people use their phones to fill out simple forms like this. It should use minimal typing by using radio buttons or suggestion lists instead of text fields. After submiting the form, the people should end up on a thank-you page that explains what happens next with their submission (it will be added to the archive).

## AI use
I used Copilot to create this prototype. I prompted it to create the directory and notes.md template, then to create a mobile-first form that follows the intent I wrote above. I provided the done list, and after approving the plan, asked it to build the responsive form page.

## Accepted / changed / rejected
I accepted the plan to build the form and then reviewed the product afterwards. I accepted the general format, however it had too many text feilds that required typing in the inital draft. I want the form to be simple to fill out using even just one thumb, so I changed one of those feilds to use a dropdown menu (the channel). I accepted the design and coloring. I accepted the suggestion to use 48em as the breakpoint so that everything below that is in one column, and above that there are two colums side-by-side.

## Dig deeper
I looked into :user-invalid (https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid) and I learned that the :invalid tag marks failed validation right away. So for example if you had a required field like your name or cartoon title, the :invalid tag would make those fields show an error right away. So that's why we used :user-invalid, because it only makes the errors appear after someone has interacted with a required field. Super handy!

## Open questions
How are error messages dealt with in accessibility? Are errors announced through screen readers? Do they have labels or their own alt text?

## Next step: what I tried
So for my next step I thought about playing around with autocomplete because I liked the idea of using information that your phone already knows about you. But, my issue was that I chose to make my form about cartoons, and our phones don't already know our cartoon preferences haha. So I wasn't sure what I could really autofill using info already on our phones. I made some of the fields optional so reduce the amount of typing, but that's not really a feature. One idea that I came up with and ended up trying was changing a free response question to a "select all that apply" question that also has an "other" option at the bottom that they can choose to select if they want and fill in themselves. I think it ended up working well for my form. When I tried my form on my phone, the name and email fields inputs were suggested by my phone info which was nice. The year input box brought up the number keyboard, and the select all that apply list allowed me to click the text/row instead of the checkbox directly. That made it easier to select my answers. An idea that didn't work on my phone was the "channel it aired on" dropdown. It showed on the computer but not on my phone.