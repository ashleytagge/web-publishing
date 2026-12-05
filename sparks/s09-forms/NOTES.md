# NOTES — s09 forms

## Intent
I am building a new rsvp page with a form that anyone can fill in. The sign up should land them on a thank-you page. This application is used to rsvp to the Tagge Family Christmas party on sunday Dec 13th. Before they rsvp they most need to know what their food assignment is, and to bring 5 dollars per family member for the left-right-center game.

Prediction: The site will use <legend> for questions and then put that question and some input fields all inside of a <fieldset> element. Different inputs types will be type="radio" for the rsvp question that asks them if they are coming or not.

What it used: It used seperate html pages for the form and response. Now that that happened, it seems obvious that it would work that way but I didn't think that far in my prediction. The multiple choice questions did use <fieldset> but the free response questions were labled fields with inputs!


## AI use
Tool used. My key prompts or instructions.
I used copilot and fed it my intent and asked it to create a new page that features a form to rsvp. Then I asked it to read my intent section and propose a plan to continue. I reviewed the plan and decided the move forward and gave it the done list. Then we generated the index.html, thank you page, and style sheet.

## Accepted / changed / rejected
I accepeted the plan to create the form but rejected one of the fields because it was unnecessary. I removed the field that asked how many members of your family were coming, that appeared right after a question that asked if your family was coming. It was redundant.

## Dig deeper
One thing I looked up was :user-invalid (https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:user-invalid) to see what it did and how it worked. I learned that :user-invalid allows error styling to show up in a form after a field is filled incorrectly. For example, the email field has type of "email" which requires the input to be in an email format. When it fails that check with a bad input, :user-invalid can style that field to indicate the error.

## Open questions
This makes sense to me.