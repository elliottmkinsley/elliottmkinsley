# Taking sensors from the bench to the field

At NAU’s [Radiant Center for Remote Sensing](https://radiant.nau.edu/), my work crosses mechanical design, electronics and software. These projects are at different stages. The first milestone for each one is figuring out what I can prove on the bench.

## Adapting automotive LiDAR for a drone

I’m working on fitting an automotive LiDAR to a DJI Matrice 600 Pro for surveys of streambeds and meadows affected by erosion. The sensor produces a cloud of points. To turn a sequence of those clouds into a useful map, we also need to know how the sensor moved during the flight.

**On the bench**, I got a Livox Horizon’s point cloud and inertial measurements streaming alongside a separate inertial measurement unit in the same ROS environment. That gave me a way to see the data from both devices before mounting them on the aircraft.

**On the aircraft**, I’m working through custom mount geometry and the power requirements of the payload. The mount has to hold the sensors in a repeatable position relative to each other. The electronics need a supply that matches their input requirements. The first flight and a survey map are future milestones.

## Assembling a multispectral camera

I helped assemble a custom six-lens thermal camera. The channels capture different parts of the spectrum so researchers can compare how a surface appears in each band. My contribution was hands-on assembly of the instrument.

## A camera that responds to field conditions

I’m working on a way to trigger a camera when heavy rainfall and seismic activity coincide. The rain collector, seismometer and camera each communicate differently.

My design uses a Raspberry Pi to translate the sensor readings into a common format. That lets me work on the event logic separately from how each device talks. An important question for field testing is how to tell a quiet sensor from one that has stopped reporting.

Solar power and unattended operation are part of the design work ahead. I haven’t deployed this system in the field yet.

[Back to my profile](../../README.md)
