# Teaching motor control by letting people feel it

I worked on a hands-on outreach kit in Northern Arizona University’s Dynamic and Active Systems Lab. One motor, a touchscreen and a set of attachments let visitors explore how an instrument measures a surface and how a controller changes the feel of a mechanism.

I developed the Python touchscreen interface and the Arduino motor firmware. A Raspberry Pi handles the PyQt6 interface and graphs. The Arduino reads a magnetic encoder over SPI and drives a brushless motor with SimpleFOC. The two exchange commands and measurements over a serial link.

[Watch my ping-pong launcher demonstration](https://www.youtube.com/watch?v=ECX7su8fADg)

## Four ways to use the same hardware

| Demonstration | What a visitor can explore |
| --- | --- |
| Atomic force microscopy | How following the height of a surface reveals a shape that’s hard to see directly, an idea used in semiconductor metrology |
| Power Pong | How changing a launcher’s motion affects where a ping-pong ball goes |
| Haptic feedback | How a motor can make a control feel different under your hand |
| Spring and damper | How stiffness changes the restoring force and damping changes how quickly movement settles |

## Why I separated the interface from motor control

Drawing a graph and driving a motor operate on different time scales. The touchscreen needs to respond when someone changes a setting. The controller has to keep responding to the encoder while the graph redraws.

I kept the feedback loop on the Arduino. The interface sends settings and displays the response. That split let me reuse the same hardware across demonstrations while giving each activity its own controls.

## Earlier work with exoskeletons

In NAU’s Biomechatronics Lab, I worked on a dynamic parameter interface for an exoskeleton. I tested communication between embedded devices, maintained the software and helped with research experiments. The interface let researchers monitor and adjust hardware parameters from one place.

[Back to my profile](../../README.md)
