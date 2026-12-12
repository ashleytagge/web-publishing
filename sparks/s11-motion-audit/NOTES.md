# NOTES — S11 Motion and an audit

## Intent
This page is going to be a signup page for elves in Santa's Village! The Holiday Park needs to be cleaned up every second saturday leading up to Chrismas and the elves are in charge of it as a community. The people coming to this event are elves, who sign up through their phones, a blind elf who uses a screenreader, and a motion sickness elf who gets dizzy from a lot of movement. I need this page to work for all those types of elves so that anyone and everyone can sign up to help clean. It can't only work for an elf using a computer and a mouse. I want the page to have one tastful use of motion, the banner sliding in gently when the page loads! I want that to help people notice the date of the next cleanup, but that won't and shouldn't move for any elf that has reduced motion turned on on their device.

## Prediction
After looking at my css I think that the validator is going to catch the little image and how it has no alt text. That mistake is in the code. But I think that I will have to catch the responsive things like if it works with the zooming in checks. I'll also need to hand check the animated banner that slides in to see if I like the speed and look of it on the page. The validators can't check whether it looks appealing or not even if the motion is working in the code.

## What it used
My prediction was right that the litle image on the page didn't have alt text.

## AI use
I used Copilot to review the Spark and create a plan to complete it. I told it to read my intent and prediciton and then execute the done list.

## Accepted / changed / rejected
I kept the Santa's Village cleanup theme and the planned holiday events. I accepted the fixes that replaced the infinite bounce, invisible focus, missing table structure, clipped notice, fixed-width schedule, low-contrast small text, and unusable sign-up text. I rejected keeping the original inline CSS, so the page uses a separate stylesheet. I also rejected a JavaScript solution because CSS media queries and semantic HTML can handle the motion and layout.

## Dig deeper
I looked up prefers-reduced-motion (https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion). It's a media query that checks whether someone has asked their computer to cut down on motion, for example because animation makes them dizzy or sick. If motion only goes inside `@media (prefers-reduced-motion: no-preference)`, people who asked for less motion never see it.

## Open questions
I am still checking which screen readers announce the table scroll region most clearly. I would also like to compare the reduced-motion result on two different devices to see whether the calm version feels consistent.
