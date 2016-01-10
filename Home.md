# Welcome to the Snowflake wiki!

This is an implementation in C of the Gravner-Griffeath algorithm. [Here](https://www.math.ucdavis.edu/static/research/infovault/gravner/Phy_Rev_E-79-2009.pdf) it is the article that explains the three-dimensional mesoscopic approach in simulating the growth of an snowflake.

## Algorithm
The Gravner-Griffeath algorithm follows this assumptions:
    1. The mesoscopic micrometer-scale building blocks are appropriately scaled translates of the fundamental prism, which has a hexagonal base of side length 1/3 and height 1.
    2. In its early stages of growth, from microscopic to mesoscopic, the crystal forms a hexagonal prism, and then it maintains this shape until it reaches the size of a few micrometers across.
    3. Diffusion outside the crystal is isotropic except possibly for a small drift in the vertical direction.
    4. Crystallization rates depend on the direction and local convexity at the boundary.
    5. Melting at the crystal edge creates a boundary layer.

There are 4 major steps in the update rule of the snowflake growth:
    1. Diffusion
    2. Freezing
    3. Attachment
    4. Melting

## Implementation

## Results
![snowflake ](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake.ppm).
![snowflake1](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_1.ppm).
![snowflake2](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_2.ppm).
![snowflake3](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_3.ppm).
![snowflake4](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_4.ppm).
![snowflake5](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_5.ppm).
![snowflake6](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_6.ppm).
![snowflake7](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_7.ppm).
![snowflake8](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_8.ppm).
![snowflake9](https://github.com/Matei94/Snowflake/blob/master/galery/snowflake_9.ppm).