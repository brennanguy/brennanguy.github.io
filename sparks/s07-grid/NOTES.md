# NOTES — S07 · Grid

## Intent
I created a website detailing popular flight locals from an Arizona Airport, used to help tourists decide where to visit and containingsome factoids about the locals.

## Prediction
I predict that grid-template-columns will break up the long column, and that display grid will be what I need to let me set the cards side by side.

## What it used
Turns out I was correct on both accounts: display grid was used to start it off, and the values imputed into grid-template-columns did the actual work

## AI use
Copilot chat in agent mode.
Command 1:
Alright, I need you to make a plan for the spark, according to what I have preposed in the Intent part of the NOTES.md; here is the assignment details: A page for someone choosing between things often ends up as **one long column**: the header, then card after card, then the quick facts the visitor actually needs to decide (opening hours, distances, prices) buried at the bottom, then the footer. On a laptop, half the screen is empty, two cards are never side by side to compare, and the facts are six scrolls away from the cards they’re about. Your job is the page on the right: a new page where the facts sit beside the cards, and the cards fit as many columns as the screen allows. It’s a new page, not a copy of S06, so all your attention goes on the layout. The page is done when the following is completed: 

sparks/s07-grid/ has its own index.html and CSS file, and it’s a new page, not a copy of an earlier Spark.
The page layout uses grid-template-areas with at least header, main, aside, and footer, and each element is placed with grid-area.
The quick facts are in an <aside> beside the cards, with real content for your topic.
The cards use repeat(auto-fit, minmax(…, 1fr)) and gap, with no fixed number of columns and no media queries.
As the window narrows, the cards drop to fewer columns, down to one at 200% zoom on a laptop, without making the page scroll sideways. (Phone widths are S08’s job.)
The order you see is the order in the HTML, and Tab follows it.
At 200% zoom, nothing overlaps or gets cut off.
NOTES.md’s Intent has your Prediction: line, and under it a What it used: line comparing your guess with the code.
The Feedback checks run for your last push shows ✅ for this page in both tables, or NOTES.md says what it found and what you did about it.
Your hub index.html links to it under Sparks. NOTES.md covers every section, in your own words. It’s committed with a meaningful message, pushed, and the live page loads.
Command 2:
The details of the plan are all good, though I meant for the locations to be locations outside of Arizona (ie: Miami) that the airport flies to. Go ahead, making sure to avoid card minimums wider than the space beside the sidebar, anything that could result in horizontal scrolling at 200% zoom, a fixed repeat(3, 1fr), cards spanning multiple columns, areas being drawn in a different order than the HTML, and media queries for the cards. Als, be sure the facts are in an aside, not a div

## Accepted / changed / rejected
I ended up keeping most of the content that the agent generated, as it did pretty well, though I did ask it to make it so there was always an equal amount of cards in every column so it never looked lopsided. I also had it align the top of the quick facts box to that of the cards and had it add a nav with a hyperlink to the home page.

## Dig deeper
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
I learned more details about how to align contents inside of a header

## Open questions
I can't say that I understand what every single grid property does, but I believe I understand what most of them do.
