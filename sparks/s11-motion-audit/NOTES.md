# NOTES — S11 Motion and an audit

## Intent
This page is going to be a signup page for elves in Santa's Village, The Holiday Park needs to be cleaned up every second saturday leading up to Chrismas and the elves are in charge of it as a community. The people coming to this event are elves, who sign up through their phones, a blind elf who uses a screenreader, and a motion sickness elf who gets dizzy from a lot of movement. I need this page to work for all those types of elves so that anyone and everyone can sign up to help clean. It can't only work for an elf using a computer and a mouse. I want the page to have one tastful use of motion, the banner sliding in gently when the page loads! I want that to help people notice the date of the next cleanup, but that won't and shouldn't move for any elf that has reduced motion turned on on their device.

## Prediction
After looking at my css I think that the validator is going to catch the little image and how it has no alt text. That mistake is in the code. But I think that I will have to catch the responsive things like if it works with the zooming in checks. I'll also need to hand check the animated banner that slides in to see if I like the speed and look of it on the page. The validators can't check whether it looks appealing or not even if the motion is working in the code.

## What it used
Validator and axe: My prediction was right that the little image on the page didn't have alt text, I found those through the axe extension and the w3c also flagged those.

Keyboard: There were links that I couldn't tab to with my keyboard. And even if I could have tabbed to them, the focus hover wasn't working, so I wouldn't have been able to tell.

320px and 200% zoom: The zoom-in checks revealed more than I expected them to. There were unresponsive tables.

Contrast: The contrast check caught some light text that fell beneath the required ratio, which surprised me because that seemed like such a simple error that I wasn't expecting it to be one of them. But when I checked it, it surely failed.

Reduced motion: I was also right that I needed to look at the motion, because the banner kept bouncing forever and that's an error.

Screen reader: The screen reader test was interesting, and its honestly hard to figure out how to use one so I understand why we want to make it as simple as possible for people who need to use one. Something I heard in this test was that the image didn't have alt text, it didn't read my anything about the image so I assume it was decorative. Also it didn't tell me the name or subject of the table before diving into it, a header would have been helpful.

## AI use
I used Copilot to review the Spark and create a plan to complete it. I told it to read my intent for the page and prediciton of a few of the checks and then had it execute the done list.

## Accepted / changed / rejected
I changed a basic theme to a Santa's Village story line hahhaha. Gotta keep it interesting this close to Christmas while school is still going. I accepeted the plan to do the assignment but that was really it, the majority of this assingment was me checker the starter page that was provided, finding errors, reporting them and suggesting fixes. So I guess I also accepted the fixes to the page after I identified issues and proposes solutions.

## Dig deeper
I looked up prefers-reduced-motion (https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) and I learned that it actually checks if someone has their computer cut down on motion, animations, and transitions. Pretty cool feature. When wemake motion and put it inside of `@media (prefers-reduced-motion: no-preference)`, then the users that prefer no motion don't see that motion we made.

## Open questions
This is a little bit random but related because of screenreader checks, but I'm wondering if there are accessibility people that can be called to help navigate unaccessible websites? I know byu has accessibility teams that can be your eyes or ears in online content through canvas and I'm just curious if that exists out in the public anywhere? or if a website isn't accessible are there no other resources?
