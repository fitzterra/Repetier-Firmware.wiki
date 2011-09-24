# Hardware settings and print quality

## Basics

Many people are confused by the many possible hardware settings. The settings are quite easy, if you understand the basics of the firmware and the physics needed for a good print. On this page, I'll try to give an overview over the most important settings and how they may have an effect on print quality.

### What the user wants

* Fast output - no one likes to wait hours for a job to complete.
* Fine details.
* No restrictions to shapes, we can print, e.g. unlimited overhangs.
* Exact copy of the model.

In contrast to our wish list, the real world physics set some limits. Some wishes even contradict each other. A fast print reduces the print quality. The trick is, to find some hardware settings balancing speed and quality.

### Physics of printing

The basic concept is very simple. We take some plastic filament, warm it up until it melts and press it to the position, where we want our object. The problem is timing and positioning. When do I need how much pressure and speed, to get the wanted result.

#### The extruder

The extruder has two parts. The filament driver and the hot end. The driver pushes the filament into the hot end, which creates a pressure

p = E * L_diff / L_ext

with

p = created preesure<br/>
E = E-modulo of the filament<br/>
L_diff = Length of fileament pushed in - equivalent length printed<br/>
L_ext = distance between filament driver and hot end melting zone.

The hot end melts the filament and uses the pressure to push it out with the "desired" speed. A simple approximation of the math behind this is Bernoulli's principle:

v_t^2/2+p_t/rho+g*z_t=v_b^2/2+p_b/rho+g*z_b+zeta*v_t^2/2

with

v_t = Filament speed at the top of the melting zone.<br/>
p_t = Pressure at the top = p from filament + air pressure.<br/>
rho = Density of the filament.<br/>
g = Gravity.<br/>
z_t = Height of the top of the melting zone.<br/>
v_b = Speed, the filament leaves the nozzle.<br/>
p_b = Pressure at the bottom.<br/>
z_b = Height of the bottom.<br/>
zeta = Friction constant.<br/>

The term g*(z_t-z_b) can be omitted for most considerations. I call it the ooze term, because it numbers the gravity on the melted filament, which causes oozing. The simplified version can be reordered, so that we get

v_b = sqrt(v_t^2*(1-zeta)+2*(p_t-p_b)/rho)

## Ooze

## Start speed

## Acceleration

## Path planning

## Trajectory smoothing

## Nozzle pressure control
