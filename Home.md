## Due Dates
#### 5/03 - Abstract and Contributions
#### 5/04 - Poster PDF Due
#### 5/05 - Presentation

## Very Rough Code Structure

**Initial Conditions**

define the boundaries for the walls (just a rectangle at least for the start to make it easier)

positions and radii of the holes

set up the initial positions for all particles and give them each a mass and radius

give at least one particle an initial velocity

**Other Values**

define a dt and max simulation time

optional - define the number of time steps between writing out the positions

for friction - define a constant for friction

**Some Specific Values**

For my pool table at home (average home size)
   
   Table is 1 x 2 meters
   
   Hole Diameter - approx. 4.75 inches (about the diameter of two balls)

Ball Diameter - approx 2.25 inches

Ball Mass - 6 oz

Coefficient of Friction for rolling ball - approx. 0.01

Speed of Break (ie hitting the initial ball into the pyramid of balls) - 20-25 mph

Average Shot Afterwards - 7-8 mph

**Main Loop**

for each time step

move the particles by velocity/dt

see if particles are removed by holes

do collision check between particles, change velocities as needed

do collision check with walls, change velocities as needed

if doing friction, lower the end velocities by some proportion of its current value

continue to the next step

## Hole Removal Algorithm

D: separation distance between the center of the hole and the particle

R_hole = radius of the hole

R_particle = radius of the particle

if D + R_particle < R_hole then remove the particle

## Particle Collision Algorithm

[Two-Dimensional Elastic Collision](https://en.wikipedia.org/wiki/Elastic_collision#Two-dimensional)

probably something from here, haven't come up with a solution myself yet

## Wall Collision Algorithm

x_min: x-coordinate of left wall

x_max: x-coordinate of right wall

x_pos: x-coordinate of particle

r: radius of particle

if (x_pos - r) < x_min

or (x_pos + r) > x_max

flip the sign of the velocity in the x direction

## Friction Algorithm

take the velocities after the two collision checks have been done, v_next

v_next = vnext * (1 - friction reduction constant)

with this formula, if the constant was .1, v_next would be reduced by 10%

other formulas can work but should probably be based on their current velocities