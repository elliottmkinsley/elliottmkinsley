# S.A.M. | Semi Autonomous Machine

On one of my first tracking tests, the robot turned its head toward my iPad and walked away from it.

**MK3**, the four-legged robot I use today, can find a magenta target on my iPad and walk over to it. It can also balance while standing. I designed and 3D printed the body, wired the electronics and tested each version on the floor.

[Try practice mode](https://elliottmkinsley.github.io/SAM-MK3/WebApp/?mock=1) · [Firmware, controller and gait tools](https://github.com/elliottmkinsley/SAM-MK3) · [Back to my projects](../../README.md)

## Getting a foot off the ground

**MK1** was about eight inches long and four inches wide. I learned 3D modeling and motor programming by trying to get one leg to take a step. I could move the legs. I never got that robot to walk.

**MK2** could walk short distances with a single Arduino Uno, metal-geared servos and a bigger battery. The gait was rough. I learned how much a step depends on where the weight sits over the feet and how well they grip the floor.

![Side view of the MK2 leg linkages during an early walking test](mk2.gif)

On **MK3**, I used the placement of the electronics to adjust the center of mass. I reinforced the printed body with metal screws and coated the feet with Flex Seal for grip.

Each leg has two servos driving a closed chain of seven links. Moving either servo changes where the foot lands. I wanted to draw a step and work backward to the two motor angles.

I exported the leg geometry from Onshape as a DXF. My gait editor uses it to solve the linkage geometry and record the servo angles as I trace a foot path. In March 2026, I got the robot to walk using a gait I’d drawn on screen.

[Watch my walkthrough of motor simulation from Onshape to Python](https://www.youtube.com/watch?v=cjf_bSou4FQ)

![The open chassis and moving legs during a test of a software-generated gait](gait-test.gif)

## Why it walked the wrong way

Three Arduino boards share the work. The **Nicla Vision** finds the target in the camera image and measures distance. The **Nano 33 BLE Sense Rev2** turns those observations into neck movement, steering and speed. It sends the final angles over UART to an **Uno** that drives eight leg servos and one neck servo.

On that first floor test, I had the steering direction reversed. Once I fixed it, the body still turned so slowly that the camera lost the target. I changed the steering response so the robot made its tightest turn when the neck turned 15° instead of 30°.

Getting it to stop was another problem. I used the size of the magenta patch in the image to judge how close the robot was. Up close, the edges of the iPad slipped out of frame and the patch could actually get smaller. The robot would start walking again.

I kept image size for slowing down on approach and used the Nicla’s time-of-flight sensor for the final stop. I set the threshold to about 30 cm.

## What I can do from the iPad

The iPad doubles as a Bluetooth controller. I can drive with a joystick, ask S.A.M. to sit or shake a paw, and tune stride and timing while I watch the feet. I switch between a diagonal trot and a four-beat crawl while the robot is standing.

**Quick Search** turns in steps and looks for the target between turns. **Auto Follow** walks toward it. I also made a scripted routine called **Seek** for filming. It acts out spotting something even in an empty room.

In [practice mode](https://elliottmkinsley.github.io/SAM-MK3/WebApp/?mock=1), select **Connect** and try the joystick or open the gait controls. The browser imitates the robot’s replies without simulating the physics of walking.

## Getting it to stand still

The Nano combines gyroscope and accelerometer readings with a complementary filter to estimate pitch and roll. When I increased the proportional gain to correct a persistent lean, the robot started wobbling again. I backed off the gain and added a limited integral term so a small tilt could build up enough correction to move the servos. This balance loop is off during Auto Follow.

I’m still working on balancing on two diagonal legs. In one December test, both lift commands reached 78% of their travel before the robot lowered the legs. That number tells me what I asked the servos to do. I still need to verify when both feet clear the floor and how long the robot can hold that position.

## How I built the software

I wrote the first motor scripts, set the servo parameters and put together the original gaits. I then directed AI coding agents to extend that work into the later firmware, vision system and tuning tools. I tested changes on the robot and used the results to decide what to change next.

## MK4 is the next design

I want to compare a simpler linear leg with my current seven-link design before I print another body. I plan to write the simulation in Isaac Sim myself and use an AI agent to develop alternative body designs for comparison. I’d like to test shoulders and ankles, train a walking policy with reinforcement learning and eventually use a 3D map to navigate a room.
