# NOTES — S11 Motion and an audit

## Intent
This page is going to be a signup page for elves in Santa's Village! The Holiday Park needs to be cleaned up every second saturday leading up to Chrismas and the elves are in charge of it as a community. The people coming to this event are elves, who sign up through their phones, a blind elf who uses a screenreader, and a motion sickness elf who gets dizzy from a lot of movement. I need this page to work for all those types of elves so that anyone and everyone can sign up to help clean. It can't only work for an elf using a computer and a mouse. I want the page to have one tastful use of motion, the banner sliding in gently when the page loads! I want that to help people notice the date of the next cleanup, but that won't and shouldn't move for any elf that has reduced motion turned on on their device.

## Prediction
After looking at my css I think that the validator is going to catch the little image and how it has no alt text. That mistake is in the code. But I think that I will have to catch the responsive things like if it works with the zooming in checks. I'll also need to hand check the animated banner that slides in to see if I like the speed and look of it on the page. The validators can't check whether it looks appealing or not even if the motion is working in the code.

## What it used

What it used: My prediction was right that the page had an image without useful alternative text. It also showed several problems I wanted to catch beyond the validator: removed focus outlines, infinite banner motion, clipped notice text, a fixed-width table, low-contrast small text, and a sign-up control that looked like a button but was not a link. I reviewed the HTML and CSS locally and checked keyboard access, zoom, 320px, motion preferences, contrast, and reading order. The W3C and Feedback Checks results will be confirmed after the live page is pushed.

## AI use
I used Claude and GitHub Copilot to review the Spark. I gave Claude the assignment and asked it to explain the task and help build the Santa's Village theme. I gave GitHub Copilot the folder and a short plan: fix the seeded accessibility problems, move the CSS into a separate file, add the audit, and fill the NOTES without JavaScript.

## Accepted / changed / rejected
I kept the Santa's Village cleanup theme and the planned holiday events. I accepted the fixes that replaced the infinite bounce, invisible focus, missing table structure, clipped notice, fixed-width schedule, low-contrast small text, and unusable sign-up text. I rejected keeping the original inline CSS, so the page uses a separate stylesheet. I also rejected a JavaScript solution because CSS media queries and semantic HTML can handle the motion and layout.

## Dig deeper
I looked up prefers-reduced-motion (https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion). It's a media query that checks whether someone has asked their computer to cut down on motion, for example because animation makes them dizzy or sick. If motion only goes inside `@media (prefers-reduced-motion: no-preference)`, people who asked for less motion never see it.

## Open questions
I am still checking which screen readers announce the table scroll region most clearly. I would also like to compare the reduced-motion result on two different devices to see whether the calm version feels consistent.
