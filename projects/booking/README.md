# Booking shared research equipment

I’m building a scheduling application for a research lab. The part that took the most care was the gap between seeing an open slot and getting a confirmed reservation. Two people can make perfectly reasonable choices from the same calendar and still end up asking for the same instrument.

I started with a prototype that used sample data. I’ve since built and tested a shared calendar, training requests and reservation handling. The project is still in development.

I built the interface in React and TypeScript, with a Node.js API and PostgreSQL behind it. The catalog covers both instruments and shared software. Instruments have calendars. Software listings show researchers how to get access.

## From finding an instrument to reserving it

Suppose a researcher needs an instrument for an hour tomorrow. They open its listing and see a required training course. They can request training there, then come back to book once a reviewer confirms completion. I kept those two steps distinct because asking for training says nothing about whether someone has finished it.

When the researcher submits a reservation, the application checks both the training record and the time slot again. That extra check matters when someone leaves a calendar open over lunch.

## Where one reservation ends

For an instrument booked by the hour, imagine someone has reserved 9 to 10 in the morning. The next person should be able to start at 10.

I treated the end of a reservation as the first available instant. That gives neighboring bookings a clean boundary without subtracting a minute or inserting a gap. I also used the lab’s local clock for scheduling so someone planning a trip from another time zone sees the hours they’ll use when they arrive.

Different instruments have different booking intervals. Three adjacent slots can become one reservation. If someone selects two blocks with a gap between them, the gap stays free. I save the selection together so a conflict in the second block won’t leave someone with half the time they asked for.

I also keep the booking interval that applied when the reservation was made. If the lab switches an item from hourly to daily scheduling, an earlier booking keeps its original meaning.

## What happens when two people click together

I let the calendar guide people toward open times and gave the database the final say on overlapping reservations. That means someone can occasionally lose a slot they just saw on screen. In exchange, the calendar can stay open for everyone while each person decides.

One test uncovered a case where two simultaneous requests could each end up waiting for the other. I added a single retry for that case. If the first reservation went through, the second person gets a clear message that the time was taken and can pick another slot.

## How I checked it

I ran competing requests against a fresh test database and checked that exactly one reservation remained for the disputed slot. I also tested a full booking in a browser and checked the calendar’s response when a selected time becomes unavailable.

For the date calculations, I used generated combinations of time ranges to exercise more cases than I could reasonably enter by hand. I also used mutation testing, which deliberately changes small pieces of logic to see whether the tests catch the difference.

[How I track equipment after checkout](../inventory/README.md) · [Back to my profile](../../README.md)
