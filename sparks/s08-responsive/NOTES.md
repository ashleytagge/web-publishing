# NOTES — <s08-responsive>

## Intent
This is a new page for someone to read this on a phone or larger screen size. This page is intended to be responsive. This specific page is the BYU student portal for registering for classes. The main section is the semester you are registering with the required classes for that semester, for example a humantieis or major elective, or general ed class where the classes you register for would be added to each relevant requirement section after registering. The sidebar is the students information such as their name, year in school, gpa, and student id number, major, and minor. The table would be the different classes that they can choose to register from. A BYU student reads this page on their phone because they need to register for a class. The first thing they should see is what they need to register for, and options.

Prediction: 
I think that this page will use overflow-x: auto on my table to make it stay and scroll in it's box instead of the whole page. I think it will also use similar css principles from s07 and p03 like grid-template-area for layout and spacing on the other areas outside of the table.

What it used:
My table did use overflow-x: auto to scroll horizontally when a screen isn't wide enough. It also used a min-width to make sure that small screens still have some room to scroll, I missed that aspect in my prediction. I didn't consider how media queries would be used in this application in my prediction either, but I think I'm still trying to understand how that works exactly.

## AI use
I used copilot to complete this spark. I filled out my intent and predication and described what the purpose of the spark was. Then I copied and pasted the done list in and said create a plan. I approved the plan and reminded it to watch out for breakpoints, using display: none, and max-width queries.

## Accepted / changed / rejected
I accepted the plan to make an intial draft and then pause for responsive testing. I rejected the colors and asked it to use BYU colors instead because I wanted it to be on theme. I also change generic data to fake data for Minnie Mouse so it was more fun and my own work.

## Dig deeper
One thing I looked up was the @media rule (https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media) and I learned that media queries are not just important, but one of the core features that support responsive design. The @media rule is used to style certain elements depending on the results of media queries that describe screen size, orientation, etc.

## Open questions
What do media queries query? I know they get your device characteristics/info to support responsiveness but is that info coming directly from my device, or is it coming from a web browser on my device? What if I don't want websites and apps to be able to figure out what kind of device I'm working on but media queries collect that info anyways?