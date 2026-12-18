# Looking for buried water leaks from the air

A cool patch on a street can be worth investigating. It can also be where a tree cast a shadow earlier in the day. The challenge is giving the person reviewing a drone flight enough context to tell the difference.

I work with Northern Arizona University’s [Dynamic and Active Systems Lab](https://dasl.nau.edu/team.html) on its [pipeline research with Salt River Project](https://dasl.nau.edu/leak-detection.html) in the Phoenix area. I’m the sole developer of the desktop application that brings the lab’s processing and analysis tools together. The underlying methods come from years of work by the research team.

## From a flight folder to a temperature profile

The old workflow required separate tools for image conversion, photogrammetry and analysis. Moving between them meant keeping track of which map went with which flight. I built the application around a single run that the researcher can reopen.

| Step | What the researcher sees | What the application does |
| --- | --- | --- |
| Import | Choose a folder of drone images | Convert the thermal imagery with FIJI and prepare the flight for stitching |
| Stitch | Review a continuous map of the survey area | Run WebODM in Docker to make an orthomosaic, a map assembled from overlapping photos |
| Trace | Draw the route of a pipe on the visible image | Align the temperature, elevation and grayscale layers, then sample a narrow strip along that route |
| Review | Compare a graph with the image directly below it | Use distance along the pipe as the horizontal axis for both views |

The last step matters when a pipe bends. A point 100 meters along the graph should still line up with the right patch of pavement after the route turns a corner.

## Why the shadows matter

I ported the lab’s MATLAB analysis to Python. It follows the sun’s position around the time of the flight and projects shadows from the elevation model. The application smooths the temperature profile with a moving average and masks unusually high objects that can distort the reading.

A reviewer can overlay the modeled shadows, adjust the criteria for a temperature anomaly and see which sections still stand out. I cache the expensive parts of the analysis so changing a threshold doesn’t require restitching the flight. Reviewers can export a report, a table of candidate locations or a map layer for follow-up.

## Checking the port

I compared the Python results with the lab’s reference workflow one layer at a time. Matching the temperature trace was a useful first check. Shadow estimates needed separate attention because the same terrain casts very different shadows in the morning and afternoon.

I built the interface with PySide6 and packaged the application for Windows and Apple Silicon Macs. Work continues on screening out objects such as streetlights using vision models developed by another engineer. The current tool flags locations for researchers to investigate. Confirming a leak takes further evidence.

[See the lab’s example thermal profile](https://dasl.nau.edu/leak-detection.html) · [Back to my profile](../../README.md)
