# NOTES — <assignment name>

## Intent
I fixed the Saturday cleanup page so that it is better suited for people who get motionsick or have to navigate with a keyboard

## Prediction
I predict that the tools will detect the constant animations and issues for the screenreader, but the issues for the phone users won't be detected

## What it Used
I don't think there were any issues that it struggled to pick up on, though, to be fair, I did fix the horizontal scrolling and constant animation without prompting from the tools.

## AI use
Copilot in agent mode
Command 1: 
Make sparks/s11-motion-audit/audit.html: an accessible audit table with a caption and four column headers: Check, How I ran it, What I found, Fix. Leave the rows empty for me. Link it from index.html.
Command 2:
Alright the first issue will be that constantly animated part. change it as little as possible, but make it so it doesn't animate all the time. 

## Accepted / changed / rejected
The things that the agent did to fix the issues all worked well, so I kept most of what it did. I did need to help it with a identifying these problems though.

## Dig deeper
https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
I learned more about what exactly perfers-reduced-motion does

## Open questions
I'm not 100% positive that I did this assignment right; maybe I'm just tired, but the instructions didn't make the most sense to me.