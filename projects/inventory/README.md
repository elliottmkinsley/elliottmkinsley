# Lab inventory | From purchase to assembly

I built an inventory application for a research lab. A purchase record can tell you who paid for a set of parts. Once those parts leave the shelf, a different set of questions comes up. Which project is using them? Which ones are inside a piece of equipment? How many could someone check out today?

I’ve released the application internally and continue to work on it. The example below uses fictional parts and quantities.

## More than a count on a shelf

I built the web interface with React and TypeScript and the API with Node.js. It runs in Docker on Linux. A purchase can include an invoice, a receipt and a calibration certificate. I keep that paperwork with the equipment record so the person checking an instrument’s history can trace it back to the purchase.

The workflow depends on what someone takes. Checking out a reusable instrument creates a balance that a person owes. Using a consumable reduces the amount left on the shelf immediately. A shared tool can stay at its bench while an engineer signs out the workspace for a project.

## Following one checkout

Imagine a project buys ten identical adapters and makes them available to other teams. An engineer on a second project checks out four and installs three in a test rig.

| What happened | On the shelf | Checked out | Of those, installed |
| --- | --- | --- | --- |
| Ten adapters are ready to use | 10 | 0 | 0 |
| The engineer takes four | 6 | 4 | 0 |
| Three go into the rig | 6 | 4 | 3 |
| The spare comes back | 7 | 3 | 3 |

I kept the purchasing project on the original record and recorded the borrowing project on the checkout. That lets the first team account for everything it bought and the second team see everything it borrowed. The lab total counts each adapter once.

## When is a part really back?

After the spare comes back, the engineer still owes three adapters. All three are installed. Accepting another return would put an adapter on the shelf while the rig still lists it as a part.

I made removal and return separate actions. Taking an adapter out of a rig leaves it in the engineer’s hands. Returning it makes it available to someone else. Keeping those steps separate also lets an engineer move a part between rigs without briefly offering it for checkout.

In the other direction, people often know which rig a part is for when they pick it up. I combined checkout and installation into a single transaction for that case. If the installation fails, the stock count and checkout history stay as they were.

## Testing two people’s changes at once

I tested what happens when one person records an installation while another returns the same last loose part. I ran the changes in both orders and checked the saved quantities after each run.

- If the return goes through first, the checkout has no loose part left to install.
- If the installation goes through first, the return has to wait until someone records the removal.

For a checkout of reusable parts, one rule has to hold either way. The number of parts still installed can never exceed the number still owed.

## Checking the history

The main screen answers “What can I take right now?” A property review starts with a different question, “How did we get here?” I keep a history of the actions behind each change. For a stock change, I check both the resulting quantities and the recorded activity against a real test database. A correct total can still hide a return credited to the wrong checkout.

[How I handled equipment reservations](../booking/README.md) · [Back to my profile](../../README.md)
