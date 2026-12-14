# NOTES — <assignment name>

## Intent
I created a ficticious website covering "creepypasta" stories, designed to be easily viewed by people in the dark without blinding white

## Prediction
Color-scheme I believe will ensure that it effectively uses the dark mode feature of the browser, and I think that --name: value will fix the new accent issue. I think that the contrast issue wouldn't be able to be fixed with a particular property, though the color-scheme property will help it be easier. :focus-visible will fix the lack of a focus ring, but I honestly have no idea how the agent will fix the "ticking an item" issue.

## What it Used
I was right on the money when it came to color-scheme, as it controled how dark mode worked and displayed, and --name: value was used many times throughout to fix many things, including the accent issue. :has fixed the ticking issue.

## AI use
Copilot in Agent mode. 
Command 1:
Here's my intent and my "done" list for sparks/s10-modern-css/. Before you write any code, list the tokens you'll create, colors and spacing, with each color's light and dark value and the contrast ratio of each text pair in both modes. No JavaScript. Wait for me to agree.
Command 2:
That looks solid to me. Just be sure to avoid a JavaScript toggle button; colors written out twice, once per mode, instead of tokens; hex values or spacing sizes left behind in other rules; dark-mode pairs under 4.5:1; a ticked item shown only by a color change, or dimmed below 4.5:1; and a focus ring that disappears in dark mode.

## Accepted / changed / rejected
I kept most everything that the agent made, as it fulfilled the requirements well. I did change almost all of the text, as a lot of it was robotic and/or illogical

## Dig deeper
https://developer.mozilla.org/en-US/docs/Web/CSS/:has
I chose to dig deeper on this because I 100% have no memory of this from class. As mentioned in my prediction, I had no idea how to code this kind of thing, but now I understand.

## Open questions
I think Google Chrome has updated their developer tools, as I'm struggling to find features I easily found before.
