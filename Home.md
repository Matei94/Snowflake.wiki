# Welcome to the Snowflake wiki!

This is an implementation in C of the Gravner-Griffeath algorithm. [Here](https://www.math.ucdavis.edu/static/research/infovault/gravner/Phy_Rev_E-79-2009.pdf) it is the article that explains the three-dimensional mesoscopic approach in simulating the growth of an snowflake.

## Team
  * Razvan MATEI 341C5 [matei.rm94@gmail.com] - Dev
  * Alex FLOREA 341C5 [alex.florea0106@gmail.com] - Dev
  * Ionut PATULEA 341C5 [ionut.patulea@gmail.com] - Dev
  * Oana SPATARELU 341C5 [oana.spatarelu17@gmail.com] - Technical writer
  * Tudor ZUGRAVU 341C5 [tudor.zugravu@gmail.com] - Dev / Tester
  * Andrei-Emanuel VASILESCU 342C5[andreivasilescu1@gmail.com] - Technical writer

## Algorithm
The Gravner-Griffeath algorithm follows this assumptions:
* The mesoscopic micrometer-scale building blocks are appropriately scaled translates of the fundamental prism, which has a hexagonal base of side length 1/3 and height 1.
* In its early stages of growth, from microscopic to mesoscopic, the crystal forms a hexagonal prism, and then it maintains this shape until it reaches the size of a few micrometers across.
* Diffusion outside the crystal is isotropic except possibly for a small drift in the vertical direction.
* Crystallization rates depend on the direction and local convexity at the boundary.
* Melting at the crystal edge creates a boundary layer.

There are 4 major steps in the update rule of the snowflake growth:
* Diffusion
* Freezing
* Attachment
* Melting

## Implementation
* Graphic module - using X11
* Branch generation - Gravner-Griffeath algorithm
* Picture build and save - saved to humad readable ppm format

## Running
```
make build
make run
make clean
```


## Results
![snowflake ](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake.png).
![snowflake1](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_1.png).
![snowflake2](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_2.png).
![snowflake3](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_3.png).
![snowflake4](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_4.png).
![snowflake5](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_5.png).
![snowflake6](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_6.png).
![snowflake7](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_7.png).
![snowflake8](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_8.png).
![snowflake9](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_9.png).